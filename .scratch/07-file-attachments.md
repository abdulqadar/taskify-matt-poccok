## Parent

#4 (Task CRUD + inline editing + quick complete)

## What to build

Users can attach files to tasks. Files are stored in Cloudflare R2 via presigned URLs, with image thumbnails generated.

## Acceptance criteria

- [ ] Attachment model: id, taskId, fileName, fileKey, fileSize, mimeType, thumbnailUrl, deletedAt, createdAt
- [ ] Upload flow: request presigned URL → upload directly to R2 → confirm upload → create Attachment record
- [ ] Max file size: 10MB per file
- [ ] Supported types: images, PDFs, text files
- [ ] Image thumbnails: generated server-side, stored in R2
- [ ] Attachment list in task modal: file name, size, thumbnail for images
- [ ] Download attachment: click → download
- [ ] Delete attachment: soft delete (deletedAt)
- [ ] API: POST /api/tasks/:taskId/attachments/presign, POST /api/tasks/:taskId/attachments/confirm, DELETE /api/attachments/:id
- [ ] E2E test: upload image → see thumbnail → download → delete → verify soft delete

## Blocked by

- #4
