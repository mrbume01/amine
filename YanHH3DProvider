package com.yanhh3d // Đổi package cho khớp repo extension của bạn

import com.lagradost.cloudstream3.*
import com.lagradost.cloudstream3.utils.*
import org.jsoup.nodes.Element

class YanHH3DProvider : MainAPI() {
    override var mainUrl = "https://yanhh3d.you"
    override var name = "YanHH3D"
    override val hasMainPage = true
    override var lang = "vi"
    override val supportedTypes = setOf(TvType.Anime, TvType.Movie)

    private object Selectors {
        // Trang chủ & tìm kiếm
        const val CARD = "article, .movie-item, .film-item, .video-item, .halim-item, .item"
        const val CARD_LINK = "a[href]"
        const val CARD_TITLE = ".title, .name, h2, h3, .entry-title, a"
        const val CARD_POSTER = "img"

        // Trang chi tiết
        const val DETAIL_TITLE = "h1.entry-title, h1.title, h1, .film-title"
        const val DETAIL_POSTER = ".poster img, .thumb img, .thumbnail img, meta[property=og:image]"
        const val DETAIL_DESC = ".description, .desc, .entry-content p, .content, meta[name=description]"
        const val EPISODE_LINK = "ul.episodes a, .episode-list a, .list-episode a, #list-eps a, .ep-item a"

        // Trình phát
        const val PLAYER_FRAME = "iframe[src], video source[src], video[src]"
    }

    override val mainPage = mainPageOf(
        "$mainUrl/page/" to "Mới cập nhật",
        "$mainUrl/danh-sach/hoat-hinh-3d/page/" to "Hoạt hình 3D",
        "$mainUrl/the-loai/huyen-huyen/page/" to "Huyền Huyễn"
    )

    private fun Element.extractPoster(): String? {
        val el = selectFirst(Selectors.CARD_POSTER) ?: return null
        val raw = el.attr("data-src").ifBlank {
            el.attr("data-lazy-src").ifBlank {
                el.attr("data-original").ifBlank { el.attr("src") }
            }
        }
        return raw.takeIf { it.isNotBlank() }?.let { fixUrlNull(it) }
    }

    private fun Element.toSearchResult(): SearchResponse? {
        val linkEl = selectFirst(Selectors.CARD_LINK) ?: return null
        val href = fixUrlNull(linkEl.attr("href")) ?: return null

        val title = selectFirst(Selectors.CARD_TITLE)?.text()?.trim()
            ?.ifBlank { linkEl.attr("title").trim() }
            ?.ifBlank { extractPoster()?.substringAfterLast("/") }
            ?: return null

        val poster = extractPoster()

        return newAnimeSearchResponse(title, href, TvType.Anime) {
            this.posterUrl = poster
        }
    }

    override suspend fun getMainPage(page: Int, request: MainPageRequest): HomePageResponse {
        val url = if (page == 1 && request.data.endsWith("/page/")) {
            mainUrl
        } else {
            "${request.data}$page"
        }

        val doc = app.get(url, referer = mainUrl).document
        val items = doc.select(Selectors.CARD)
            .mapNotNull { it.toSearchResult() }
            .distinctBy { it.url }

        return newHomePageResponse(request.name, items, hasNext = items.isNotEmpty())
    }

    override suspend fun search(query: String): List<SearchResponse> {
        val encoded = java.net.URLEncoder.encode(query.trim(), "UTF-8")
        val candidates = listOf(
            "$mainUrl/?s=$encoded",
            "$mainUrl/tim-kiem/$encoded"
        )

        for (searchUrl in candidates) {
            val res = runCatching {
                val doc = app.get(searchUrl, referer = mainUrl).document
                doc.select(Selectors.CARD)
                    .mapNotNull { it.toSearchResult() }
                    .distinctBy { it.url }
            }.getOrDefault(emptyList())

            if (res.isNotEmpty()) return res
        }
        return emptyList()
    }

    override suspend fun load(url: String): LoadResponse? {
        val doc = app.get(url, referer = mainUrl).document

        val title = doc.selectFirst(Selectors.DETAIL_TITLE)?.text()?.trim()
            ?: doc.selectFirst("meta[property=og:title]")?.attr("content")?.trim()
            ?: return null

        val poster = doc.selectFirst(Selectors.DETAIL_POSTER)?.let { el ->
            if (el.tagName() == "meta") el.attr("content") else el.attr("data-src").ifBlank { el.attr("src") }
        }?.takeIf { it.isNotBlank() }?.let { fixUrlNull(it) }

        val plot = doc.selectFirst(Selectors.DETAIL_DESC)?.let { el ->
            if (el.tagName() == "meta") el.attr("content") else el.text()
        }?.trim()

        val episodes = doc.select(Selectors.EPISODE_LINK)
            .mapNotNull { a ->
                val epHref = fixUrlNull(a.attr("href")) ?: return@mapNotNull null
                val rawName = a.text().trim().ifBlank { a.attr("title").trim() }
                val epNum = Regex("""\d+""").find(rawName)?.value?.toIntOrNull()
                Episode(
                    data = epHref,
                    name = rawName.ifBlank { "Tập ${epNum ?: ""}".trim() },
                    episode = epNum
                )
            }
            .distinctBy { it.data }

        // Nếu trang phát thẳng ngay trên trang chi tiết (không có danh sách tập)
        val finalEpisodes = episodes.ifEmpty {
            listOf(Episode(data = url, name = "Full", episode = 1))
        }

        return newAnimeLoadResponse(title, url, TvType.Anime) {
            this.posterUrl = poster
            this.plot = plot
            addEpisodes(DubStatus.Subbed, finalEpisodes)
        }
    }

    private fun isJunkStream(url: String): Boolean {
        val lower = url.lowercase()
        return lower.contains("google") ||
            lower.contains("facebook") ||
            lower.contains("analytics") ||
            lower.contains("histats") ||
            lower.contains("ads") ||
            lower.endsWith(".html") && !lower.contains("embed")
    }

    override suspend fun loadLinks(
        data: String,
        isCasting: Boolean,
        subtitleCallback: (SubtitleFile) -> Unit,
        callback: (ExtractorLink) -> Unit
    ): Boolean {
        val response = app.get(data, referer = mainUrl)
        val doc = response.document
        val rawHtml = response.text
        var found = false

        // 1. Bắt trực tiếp link .m3u8 / .mp4 trong HTML (nếu có)
        val directRegex = Regex("""https?://[^\s"'<>\\]+\.(?:m3u8|mp4)(?:\?[^\s"'<>\\]*)?""", RegexOption.IGNORE_CASE)
        directRegex.findAll(rawHtml).map { it.value.replace("\\/", "/") }.distinct().forEach { mediaUrl ->
            if (!isJunkStream(mediaUrl)) {
                val type = if (mediaUrl.contains(".m3u8", true)) ExtractorLinkType.M3U8 else ExtractorLinkType.VIDEO
                callback.invoke(
                    newExtractorLink(
                        source = name,
                        name = "$name Direct",
                        url = mediaUrl,
                        type = type
                    ) {
                        this.referer = data
                        this.quality = Qualities.Unknown.value
                    }
                )
                found = true
            }
        }

        // 2. Bắt iframe / video source và đẩy qua extractor có sẵn của CloudStream
        val frames = doc.select(Selectors.PLAYER_FRAME)
            .mapNotNull { el ->
                val src = el.attr("data-src").ifBlank { el.attr("src") }
                fixUrlNull(src)
            }
            .filterNot { isJunkStream(it) }
            .distinct()

        for (frameUrl in frames) {
            val ok = runCatching {
                loadExtractor(frameUrl, data, subtitleCallback, callback)
            }.getOrDefault(false)
            if (ok) found = true
        }

        return found
    }
}
