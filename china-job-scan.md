# 回国岗位扫描 · China Job Scan

Daily scan of BIE / BI / data engineering / data science / AI-engineer roles in Shanghai, Hangzhou and Chengdu for a planned return to China.

## Rules encoded in the product

- **双休 (two-day weekend) is a hard filter** — 大小周 / 单休 / 996 excluded outright; postings that don't state rest days are labelled 「双休未注明」 and demoted, never assumed
- Salary floor: Shanghai/Hangzhou monthly ceiling ≥ ¥20k, Chengdu etc. ≥ ¥18k; salary provenance marked （明示 vs AI估算 vs 未披露）
- Dedup by normalized posting link; confirmed-双休 ranked strictly before unstated

## UI

- Data-dense editorial list; job title full-width (mobile-safe wrapping), salary + match score below the title
- Rest-day label on every posting; 只看双休 filter, favourite / applied / not-interested / notes, manual-add form for postings found elsewhere
