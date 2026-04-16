# YouTube Infographic Library

Thư viện tóm tắt video YouTube thành infographic học tập, có deep-link timestamp.

**Live site:** https://ngocanhpham.pages.dev

## Cấu trúc

```
.
├── index.html              # Trang chủ (danh sách infographic)
├── claude-code/
│   └── index.html          # Infographic Claude Code Full Course
└── ...                     # Thêm video mới = thêm folder mới
```

## Thêm video mới

1. Tạo folder mới với tên URL-friendly (ví dụ `ai-masterclass/`)
2. Copy file `index.html` (đã tạo từ template) vào folder đó
3. Mở `index.html` ở root, thêm card mới vào grid
4. Commit + push → Cloudflare tự deploy

## Stack

- Tailwind CSS (CDN)
- Alpine.js (CDN)
- AOS + CountUp.js (CDN)
- Deploy: Cloudflare Pages
