# Naver project cases

The website stores reviewed project content in `data/case-studies.json`.
It does not fetch Naver posts at runtime, and no scheduled import is configured.

The 2026-11-09 update adds four missing posts and 17 source photographs.
Existing case records and detail pages were preserved. Robot photographs are
identified as office tests, as stated in the source. Conflicting camera counts
in the rice-cooker source were intentionally omitted.

## Check coverage

Run `python scripts/import-reviewed-blog-cases.py` from the repository root.
Exit code 0 means all category posts are represented; 1 means missing posts.
Network or source-format errors fail visibly rather than reporting no omissions.
The checker follows category pagination, including categories with more than
30 posts, and fails if pagination stops before the reported total is reached.

## Reviewed import

Review each source and add its content to `data/blog-case-additions.json`.
Install `beautifulsoup4`, then run
`python scripts/import-reviewed-blog-cases.py --apply`.
Only reviewed entries with new slugs are imported. Existing detail pages are
not regenerated. Check source images, descriptions, links, mobile layout and
the Git diff before publishing. This command is not an automatic publishing job.

Source URLs, photograph counts and review notes are recorded in
`docs/blog-case-import-2026-11.json`.

## December 2026 update

On 2026-12-08 the category contained 29 posts. Four missing cases were added
with 41 unique inspection and field images. The previous 25 case records and
their detail pages were preserved. Source cover illustrations were excluded.
Images are grouped with the relevant technical explanations in `articleSections`.

The reviewed inputs are in `data/blog-case-additions-2026-12.json`. Import with
`python scripts/import-reviewed-blog-cases.py --apply --manifest data/blog-case-additions-2026-12.json`.
The dated audit is `docs/blog-case-import-2026-12-08.json`. Importing an existing
slug does not overwrite it; revisions to existing cases require a separate review.
