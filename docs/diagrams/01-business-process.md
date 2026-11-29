# 01 — Business process (As-Is / To-Be)

Tip Jar คือเดโมสมุดบันทึก "ใบเสร็จ" ทิปในเบราว์เซอร์: เลือก ฿50/฿100/฿200/฿500 หรือพิมพ์จำนวน ใส่โน้ต แล้วบันทึกลง localStorage หน้าแสดงว่า "No payment rail connected" และไม่เคยตัดเงินจริง ไม่มีบัญชีและไม่เก็บข้อมูลทิปบน server (server ส่งได้เฉพาะรายงานข้อผิดพลาดไป Sentry เมื่อตั้ง DSN) และ `/api/mcp` ตอบได้เฉพาะ initialize กับรายการ tool ที่ว่าง

Last reviewed: 2026-11-28 · commit `a7922c4`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["CI: shared Node workflow + security scan"]
  PUSH -->|"Vercel Git link builds main, production updates when the build succeeds, verified 2026-11-28"| VERCEL["Vercel project"]
  VERCEL -->|"production = main HEAD da4c61d, latest deploy a Vercel CLI redeploy of main, verified 2026-11-28"| SITE["live site"]
  SITE --> PAGE["app/page.tsx client page, as in main"]
  PAGE --> LOAD{"localStorage tip-jar-v2 readable and valid?"}
  LOAD -->|"no, bad JSON, not a list"| EMPTYL["empty ledger"]
  LOAD -->|yes| LIST["tips via parseTips, malformed entries dropped"]
  EMPTYL --> VIEW["ledger newest first, running total and count"]
  LIST --> VIEW
  VIEW --> AMT["pick a denomination or type an amount, add note"]
  AMT --> VAL{"createTip: amount finite and greater than zero?"}
  VAL -->|no| ERR["error message, nothing written"]
  VAL -->|yes| WRITE["tipStore.set: update ledger"]
  VIEW --> RM["Remove one or Clear ledger, toast with Undo"]
  RM --> WRITE
  RM --> UNDO["Undo in toast: restoreRemoved"]
  UNDO --> WRITE
  WRITE --> NOMONEY["no payment provider called, no money moves"]
  WRITE -->|"localStorage write ok"| TABS["storage event refreshes other tabs"]
  WRITE -->|"storage blocked or full"| MEM["kept in memory for this tab only, no storage event"]
  SRV["server request error: instrumentation onRequestError"] -. "only if DSN set, same scrub" .-> SENTRY
  PAGE -. "error, only if NEXT_PUBLIC_SENTRY_DSN set" .-> SENTRY["Sentry, errors only: beforeSend drops request, user, breadcrumbs, extra, stack vars and URL queries"]
  MCPCALL["MCP client POST /api/mcp"] --> MCP{"method"}
  MCP -->|"initialize, tools/list"| EMPTY["answers, tool list is empty"]
  MCP -->|"tools/call, unknown method, bad JSON"| RPCERR["JSON-RPC error, HTTP 400"]
```

Sources: `app/page.tsx`, `lib/tip-jar.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- ไม่มี Stripe หรือ payment rail ใดๆ และไม่มีกำแพงขอบคุณสาธารณะ (`PRODUCT.md`)
- known limit: Remove ข้ามแท็บอาจทับทิปที่อีกแท็บเพิ่งบันทึก และลำดับ Undo ข้ามแท็บอาจไม่เรียงตามวันที่ (`PRODUCT.md` §Known limits)
- ข้อยกเว้นของ "อยู่ในเบราว์เซอร์เท่านั้น": ถ้าตั้ง `NEXT_PUBLIC_SENTRY_DSN` รายงานข้อผิดพลาดที่ผ่าน `scrubEvent` ใน `lib/sentry.ts` จะถูกส่งไป Sentry; ไม่ส่ง tracing หรือ replay

## To-Be

ไม่มี To-Be ที่เขียนไว้ สำหรับกระบวนการของแอป (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ และเป้าหมาย deploy ผ่าน Vercel Git ซึ่งทำแล้ว ดูตาราง Gap)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | push ไป main ไม่ deploy (Vercel link ชี้ repo เดิม deploy ด้วย CLI) → Vercel Git เชื่อม repo นี้ push แล้ว deploy | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9, เขียนไว้ 2026-10-23); Vercel API 2026-11-28: project `bookchaowalit-donation-tip-jar-frontend` Git link → `bookchaowalit-website/community-donation-tip-jar-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการ (ฟีเจอร์ใหม่ เช่น เก็บข้อมูลฝั่ง server) → owner กำหนดหรือยืนยันว่าคงเป็นเดโมในเบราว์เซอร์ | decide | owner | ไม่มีใน `PRODUCT.md` ส่วน What does not work |

## Open questions

- เรื่อง deploy ไม่มีคำถามค้าง: Vercel Git link ชี้ repo นี้ branch `main` (ตรวจ 2026-11-28) production = main HEAD da4c61d
- ข้อจำกัดข้ามแท็บที่บันทึกไว้ใน `PRODUCT.md` §Known limits ยังไม่มี To-Be ว่าจะแก้หรือไม่
