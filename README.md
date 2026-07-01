# Dear Wish v1.0

Pink dashboard productivity app with Tasks, Wishlist, Calendar, categories, inline editing, image upload/paste, order controls, and local saving.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite.

## Deploy to Vercel

Recommended:
1. Publish this folder to GitHub.
2. In Vercel, choose **Add New → Project → Import Git Repository**.
3. Select this repo.
4. Use:
   - Framework: Vite
   - Install Command: npm install
   - Build Command: npm run build
   - Output Directory: dist
5. Deploy.

## GitHub Desktop

1. Open GitHub Desktop.
2. File → Add Local Repository.
3. Select this folder.
4. If asked, create a repository.
5. Commit changes.
6. Publish repository.
7. Connect that GitHub repo to Vercel.

## Notes

This version stores data in the browser using LocalStorage.
Cloud/iCloud sync, .exe/.dmg packaging, and App Store packaging are planned for later versions.


## v1.0.1
- Task filter buttons now work: All / To-do / Completed.
- Removed inactive Sort controls from task filters.
- Selected filter is highlighted and saved in localStorage.


## v1.0.3
- Shopping category detail title layout adjusted.
- Emoji now sits directly beside the category title.
- Title group is centered as one unit.


## v1.0.5
- Shopping 상세 제목을 가운데 정렬하고 이모티콘을 제목 왼쪽 옆에 배치
- Wishlist 휴지통 버튼 크기/정렬 수정
