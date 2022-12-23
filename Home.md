# PRs awaiting merging

* [Augment tag searching to consider individual ItemValues instead of the delimited tags field](https://github.com/jellyfin/jellyfin/pull/8914)
* [Increasing limit of returned results from searches](https://github.com/jellyfin/jellyfin-web/pull/4213)
* [Fix image searching to prioritize explicit language match if searching in English](https://github.com/jellyfin/jellyfin/pull/8946)


# Things that bug me that I haven't made PRs for

* OSX VSCode Jellyfin instance cleans names by stripping accents, but docker container doesn't
* Images are pulled in interpreting no language as English, resulting in higher rated non-language posters being applied by default. [Issue #8925](https://github.com/jellyfin/jellyfin/issues/8925)
* Metadata doesn't contain original language, no way to filter on that
* Filtering on year seems to be gone?