# My changes on top of upstream

This repository is a **fork of [ck-ys/SmartDock](https://github.com/ck-ys/SmartDock)** (Apache License 2.0).
The original project is the work of its author; this fork keeps upstream history and adds my
reproduction notes and one real bug fix.
See `LICENSE` and `NOTICE` for the original copyright and license.

## What I added

### 1. Frontend bug fix: mission form validation

File: `frontend/src/views/dcs/mission/index.vue`

- Removed `prop="assigneeUserIds" required` from the “目标成员” form item.
- Reason: `form` has no `assigneeUserIds` field; the actual selection is bound to the
  `assigneeIds` ref, and `save()` already validates it manually. The invalid prop made
  Element Plus validate a non-existent field, so the form could show wrong validation state.
- The fix aligns the form item with the actual model and the existing manual validation.

### 2. Reproduction notes

- `notes/smartdock-reproduction-summary.md` — architecture map, one-request flow, key design points,
  what I reproduced, and known gaps.

## What I did (honest scope)

- Read through the agent runtime / tool SPI / HITL / SSE / profile-engine code paths and wrote
  reproduction notes (the long-form notes live in my local study archive).
- Ran the project locally (JDK 21 + PostgreSQL 17 + Redis + frontend) and verified the main flow.
- Fixed the frontend validation bug above.
- I did **not** author the upstream system; this is reproduction + a small fix + documentation.

## Verify

```bash
# frontend
cd frontend && npm install && npm run dev
# backend: see upstream README (JDK 21, PostgreSQL 17, Redis)
```

## My notes

`my-notes/` contains my reproduction summary, study notes and Q&A records (my own questions and
the discussion answers). It is isolated from the upstream code, in one extra directory.
