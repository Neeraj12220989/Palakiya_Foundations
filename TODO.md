# TODO - Articles module sync & author modal

- [ ] Update backend `GET /api/articles/:slug` to include `authors` (m2m) consistently.
- [ ] Refactor frontend `ArticleDetail.jsx` author modal:
  - [ ] Other contributions show thumbnail + “Read More” link
  - [ ] Exclude current article from the list
- [ ] Refactor frontend `ArticleCard.jsx` to display author name from `article.authors` (fallback to legacy `article.author`).
- [ ] Refactor frontend author-name click logic (ensure it always uses m2m authors and is robust).
- [ ] Review admin `ManageArticles.jsx` popup author articles list; ensure it renders consistent fields (add thumbnail/read more if needed).
- [ ] Run backend/frontend lint/build/tests as available.

