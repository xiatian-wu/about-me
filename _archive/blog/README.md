Archived Blog tab. Jekyll ignores `_archive/`, so nothing here is built.

To restore:

    git mv _archive/blog/blog.md _pages/blog.md
    git mv _archive/blog/_posts _posts

The layout (`_layouts/blog-topics.liquid`) and blog settings in `_config.yml` were left in place.
