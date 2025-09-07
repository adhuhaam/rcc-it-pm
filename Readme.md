# IT Consulting PM Web App — Technical Blueprint (v1)

This document is a practical, implementation‑ready plan for a project/task management system tailored for an IT consulting company. It covers core features (projects, tasks, assignees, blueprints, per‑project whiteboard), architecture, data model, APIs, realtime, permissions, and a Next.js + Node + Postgres reference implementation you can stand up immediately.

---

## 1) Product scope

### Core use cases

* Create projects with stages/milestones, members, and due dates.
* Plan and track tasks (status, priority, assignees, estimates, time tracking, attachments, comments, checklists, labels, watchers).
* Upload and display **blueprints** (PDF, images, diagrams) with versioning + preview.
* **Whiteboard per project** for discovery/brainstorming (sticky notes, shapes, connectors, images) with realtime multi‑cursor.
* Dashboards: My Tasks, Project Overview, Resource Load, Timeline/Gantt, Kanban, Calendar.
* Notifications (in‑app + email) and @mentions.
* Audit trail and activity feed.

### Roles & permissions (RBAC)

* **Super Admin**: Org settings, members, billing, all projects.
* **Project Admin**: Manage project, members, permissions, blueprints, whiteboard settings.
* **Contributor**: Create/edit tasks, comments, upload attachments/blueprints.
* **Viewer**: Read‑only project & tasks; can comment if allowed per project.

Optional: fine‑grained permissions by feature (e.g., who can delete tasks/whiteboard frames, who can export, etc.).

---

## 2) Architecture

* **Frontend**: Next.js 14 (App Router), React 18, TypeScript, Tailwind, shadcn/ui.
* **Auth**: NextAuth (email/password, OAuth optional), JWT sessions; organization + project membership.
* **Backend**: Next.js server actions + **tRPC** or REST routes; background jobs via BullMQ/Redis.
* **Database**: PostgreSQL (Prisma ORM). Full‑text search via Postgres `tsvector`.
* **Realtime**: WebSockets (Socket.IO) or Pusher/Ably. Presence & live cursors for the whiteboard; task board live updates.
* **Files**: Object storage (S3 compatible: DO Spaces, MinIO) via signed URLs; PDF/image previews via client (PDF.js) and server thumbnails (Sharp + queue).
* **Whiteboard**: tldraw or perfect‑freehand + yjs for CRDT sync (or tldraw + Liveblocks/Pusher for state sync).
* **Observability**: Pino logs, Sentry, Drizzle Studio/Prisma Studio for dev.
* **Infra**: Docker, Nginx reverse proxy, CI/CD (GitHub Actions). One‑click dev with `docker compose up`.

---

## 3) Data model (ER summary)

* **User**(id, name, email, role, avatar, status)
* **Organization**(id, name, domain)
* **OrgMember**(orgId, userId, role)
* **Project**(id, orgId, key, name, description, startDate, dueDate, status)
* **ProjectMember**(projectId, userId, role)
* **Sprint**(id, projectId, name, startDate, endDate)
* **Task**(id, projectId, sprintId?, parentId?, title, description, status, priority, estimate, dueDate, createdBy, archivedAt?)
* **TaskAssignee**(taskId, userId)
* **TaskLabel**(id, orgId, name, color)
* **TaskLabelJoin**(taskId, labelId)
* **Checklist**(id, taskId, title)
* **ChecklistItem**(id, checklistId, title, done)
* **Comment**(id, projectId, taskId?, authorId, body, mentions\[])
* **Attachment**(id, projectId, taskId?, url, kind, filename, size, mime, uploadedBy)
* **Blueprint**(id, projectId, title)
* **BlueprintVersion**(id, blueprintId, version, url, thumbnailUrl, uploadedBy)
* **Whiteboard**(id, projectId, lastActivityAt)
* **WhiteboardSnapshot**(id, whiteboardId, dataJSON, createdBy)
* **Activity**(id, projectId, actorId, verb, entityType, entityId, metaJSON, createdAt)
* **Notification**(id, userId, kind, dataJSON, readAt?)
* **TimeLog**(id, taskId, userId, startedAt, endedAt, durationSeconds, note)

Indexes: full‑text on Task(title, description), Comment(body); search by project, assignee, status, dueDate.

---

## 4) Prisma schema (excerpt)

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  avatar    String?
  role      Role     @default(USER)
  status    String   @default("active")
  orgs      OrgMember[]
  projects  ProjectMember[]
  comments  Comment[] @relation("CommentAuthor")
  activities Activity[] @relation("ActivityActor")
  notifications Notification[]
  timelogs   TimeLog[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum Role { SUPER_ADMIN ORG_ADMIN USER }

enum ProjectRole { PROJECT_ADMIN CONTRIBUTOR VIEWER }

enum TaskStatus { BACKLOG TODO IN_PROGRESS REVIEW DONE ARCHIVED }

enum Priority { LOW MEDIUM HIGH URGENT }

model Organization { id String @id @default(cuid()) name String domain String? members OrgMember[] projects Project[] createdAt DateTime @default(now()) }

model OrgMember { id String @id @default(cuid()) org Organization @relation(fields: [orgId], references: [id]) orgId String user User @relation(fields: [userId], references: [id]) userId String role Role @default(USER) @@unique([orgId, userId]) }

model Project { id String @id @default(cuid()) org Organization @relation(fields: [orgId], references: [id]) orgId String key String @unique name String description String? status String @default("active") startDate DateTime? dueDate DateTime? members ProjectMember[] sprints Sprint[] tasks Task[] blueprints Blueprint[] whiteboard Whiteboard? activities Activity[] createdAt DateTime @default(now()) updatedAt DateTime @updatedAt }

model ProjectMember { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String user User @relation(fields: [userId], references: [id]) userId String role ProjectRole @default(CONTRIBUTOR) @@unique([projectId, userId]) }

model Task { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String sprint Sprint? @relation(fields: [sprintId], references: [id]) sprintId String? parent Task? @relation("TaskParent", fields: [parentId], references: [id]) parentId String? children Task[] @relation("TaskParent") title String description String? status TaskStatus @default(TODO) priority Priority @default(MEDIUM) estimate Int? dueDate DateTime? createdBy String assignees TaskAssignee[] labels TaskLabelJoin[] comments Comment[] attachments Attachment[] timelogs TimeLog[] archivedAt DateTime? createdAt DateTime @default(now()) updatedAt DateTime @updatedAt @@index([projectId, status, priority]) }

model TaskAssignee { id String @id @default(cuid()) task Task @relation(fields: [taskId], references: [id]) taskId String user User @relation(fields: [userId], references: [id]) userId String @@unique([taskId, userId]) }

model TaskLabel { id String @id @default(cuid()) orgId String name String color String TaskLabelJoin TaskLabelJoin[] @@unique([orgId, name]) }

model TaskLabelJoin { id String @id @default(cuid()) task Task @relation(fields: [taskId], references: [id]) taskId String label TaskLabel @relation(fields: [labelId], references: [id]) labelId String @@unique([taskId, labelId]) }

model Comment { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String? task Task? @relation(fields: [taskId], references: [id]) taskId String? author User @relation("CommentAuthor", fields: [authorId], references: [id]) authorId String body String mentions String[] createdAt DateTime @default(now()) }

model Attachment { id String @id @default(cuid()) projectId String taskId String? url String kind String filename String size Int mime String uploadedBy String createdAt DateTime @default(now()) }

model Blueprint { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String title String versions BlueprintVersion[] createdAt DateTime @default(now()) }

model BlueprintVersion { id String @id @default(cuid()) blueprint Blueprint @relation(fields: [blueprintId], references: [id]) blueprintId String version Int url String thumbnailUrl String? uploadedBy String createdAt DateTime @default(now()) @@unique([blueprintId, version]) }

model Whiteboard { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String lastActivityAt DateTime? snapshots WhiteboardSnapshot[] }

model WhiteboardSnapshot { id String @id @default(cuid()) whiteboard Whiteboard @relation(fields: [whiteboardId], references: [id]) whiteboardId String dataJSON Json createdBy String createdAt DateTime @default(now()) }

model Activity { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String actor User @relation("ActivityActor", fields: [actorId], references: [id]) actorId String verb String entityType String entityId String metaJSON Json createdAt DateTime @default(now()) }

model Notification { id String @id @default(cuid()) user User @relation(fields: [userId], references: [id]) userId String kind String dataJSON Json readAt DateTime? createdAt DateTime @default(now()) }

model Sprint { id String @id @default(cuid()) project Project @relation(fields: [projectId], references: [id]) projectId String name String startDate DateTime endDate DateTime tasks Task[] }

model TimeLog { id String @id @default(cuid()) task Task @relation(fields: [taskId], references: [id]) taskId String user User @relation(fields: [userId], references: [id]) userId String startedAt DateTime endedAt DateTime durationSeconds Int note String? }
```

---

## 5) API surface (tRPC/REST outline)

### Auth & org

* `POST /api/auth/register` – create user & org (optionally invite flow)
* `POST /api/auth/login` – session
* `POST /api/org/{orgId}/invite` – invite by email

### Projects

* `GET /api/projects?orgId=` – list
* `POST /api/projects` – create `{orgId, key, name, ...}`
* `GET /api/projects/{id}` – detail + stats
* `PATCH /api/projects/{id}` – update
* `POST /api/projects/{id}/members` – add member `{userId, role}`

### Tasks

* `GET /api/projects/{id}/tasks?filter=...` – pagination, filters (assignee, status, sprint, label, search)
* `POST /api/tasks` – create
* `PATCH /api/tasks/{id}` – inline edits
* `POST /api/tasks/{id}/assignees` / `DELETE /api/tasks/{id}/assignees/{userId}`
* `POST /api/tasks/{id}/labels` / `DELETE ...`
* `POST /api/tasks/{id}/checklist` / `PATCH /api/checklist/{id}` / `PATCH /api/checklist-item/{id}`
* `POST /api/tasks/{id}/comment` – mentions `@user`
* `POST /api/tasks/{id}/attachments` – signed URL flow

### Blueprints

* `GET /api/projects/{id}/blueprints`
* `POST /api/blueprints` – create container
* `POST /api/blueprints/{id}/upload` – create new version (S3 signed URL)
* `GET /api/blueprints/{id}/versions` – version history

### Whiteboard

* `GET /api/projects/{id}/whiteboard`
* WebSocket namespace: `/ws/whiteboard/{id}` with messages `{type: "patch"|"presence"|"cursor", payload}` (CRDT or op set)
* `POST /api/whiteboard/{id}/snapshot` – manual save & name

### Activity & notifications

* `GET /api/projects/{id}/activity` – stream (cursor pagination)
* `GET /api/notifications` / `PATCH /api/notifications/{id}` mark read

### Time tracking

* `POST /api/tasks/{id}/timelog {startedAt, endedAt, note}`
* `GET /api/users/me/timelogs?from&to` – reports

---

## 6) Realtime design

* **Socket rooms** per project & per whiteboard; join on page load.
* Events: `task.updated`, `task.created`, `comment.created`, `blueprint.version.created`, `presence.changed`, `cursor.moved`, `whiteboard.patch`.
* Use optimistic updates on client; reconcile by server ack.
* Persist whiteboard via CRDT (yjs documents) or operation logs; snapshot on intervals.

---

## 7) Files & blueprints

* Accept: PDF, PNG, JPG, SVG; max size configurable.
* Store originals in S3; generate thumbnails for PDFs (first page) & images via Sharp in a worker.
* Keep **version numbers**; soft‑delete old versions; allow rollback.
* Preview: PDF.js viewer tab with page thumbnails and comments anchored by page + xy position.

---

## 8) Security & compliance

* Row‑level access checks: user must be member of project or org admin.
* Signed URL uploads + server‑side mime checks; antivirus scan optional (ClamAV container).
* Rate limiting per IP/user for write endpoints; CSRF on non‑JSON forms.
* Audit Activity for all mutating actions.

---

## 9) UI/UX blueprint

* **Global**: Sidebar (Projects, My Tasks, Calendar, Reports, Admin), topbar search + quick add.
* **Project Overview**: status cards, burndown, recent activity, members, blueprint panel.
* **Kanban**: columns = TaskStatus; drag & drop; WIP limits; quick filters (me, priority, label).
* **Gantt/Timeline**: sprints/milestones; drag to adjust dates.
* **Calendar**: task due dates; ICS export.
* **Blueprints**: list + version history; PDF/image preview with comments.
* **Whiteboard**: tldraw canvas; toolbar (select, pen, shapes, sticky, connector, image, text); mini‑map; presence cursors; export PNG/PDF; snapshots.
* **People/Resources**: workload heatmap; vacation overlays.

---

## 10) Reference implementation (Next.js 14 + Prisma) — key files

*(Kept for reference if you ever want a React/Node stack.)*

---

## 10B) Reference implementation (Laravel + Flutter) — key files

### Laravel

**Install & scaffold**

```bash
composer create-project laravel/laravel itpm
cd itpm
php artisan key:generate
composer require laravel/sanctum beyondcode/laravel-websockets predis/predis guzzlehttp/guzzle spatie/laravel-permission intervention/image
# publish Sanctum resources if needed, then
php artisan migrate
```

**routes/api.php (excerpt)**

```php
Route::post('/login', [AuthController::class, 'login']);
Route::middleware('auth:sanctum')->group(function(){
  Route::apiResource('projects', ProjectController::class);
  Route::get('projects/{project}/tasks', [TaskController::class,'index']);
  Route::apiResource('tasks', TaskController::class)->only(['store','show','update']);
  Route::post('tasks/{task}/comments', [CommentController::class,'store']);
  Route::post('tasks/{task}/attachments', [AttachmentController::class,'store']);
  Route::post('blueprints', [BlueprintController::class,'store']);
  Route::post('blueprints/{blueprint}/upload', [BlueprintController::class,'upload']);
});
```

**Broadcast channel (presence)**

```php
Broadcast::channel('project.{projectId}', function($user, $projectId){
  return $user->projects()->where('project_id',$projectId)->exists();
});
```

**Signed upload controller (S3 compatible)**

```php
public function signedUpload(Request $r) {
  $path = 'blueprints/'.Str::uuid().'/'.$r->get('filename');
  // generate a short lived signed URL using your S3 client helper
  $url = app(S3Signer::class)->putSignedUrl($path, $r->get('mime'), 120);
  return response()->json(['url' => $url, 'key'=>$path]);
}
```

### Flutter

**pubspec.yaml (core deps)**

```yaml
dependencies:
  flutter: { sdk: flutter }
  flutter_riverpod: ^2.5.1
  dio: ^5.7.0
  go_router: ^14.2.0
  freezed_annotation: ^2.4.1
  json_annotation: ^4.9.0
  web_socket_channel: ^3.0.1
  flutter_secure_storage: ^9.2.2
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  file_picker: ^8.0.6
  syncfusion_flutter_pdfviewer: ^25.2.3
  intl: ^0.19.0

dev_dependencies:
  build_runner: ^2.4.10
  freezed: ^2.5.2
  json_serializable: ^6.8.0
```

**API client provider**

```dart
final dioProvider = Provider<Dio>((ref){
  final d = Dio(BaseOptions(baseUrl: const String.fromEnvironment('API_BASE', defaultValue: 'https://api.example.com')));
  return d;
});
```

**Model (Freezed)**

```dart
@freezed
class Task with _$Task {
  const factory Task({
    required String id,
    required String projectId,
    required String title,
    String? description,
    required String status,
    required String priority,
  }) = _Task;
  factory Task.fromJson(Map<String, dynamic> json) => _$TaskFromJson(json);
}
```

**Provider**

```dart
final tasksProvider = FutureProvider.family<List<Task>, String>((ref, projectId) async {
  final dio = ref.watch(dioProvider);
  final res = await dio.get('/projects/$projectId/tasks');
  return (res.data['data'] as List).map((e)=>Task.fromJson(e)).toList();
});
```

**WebSocket (whiteboard channel)**

```dart
final wsProvider = Provider.family<WebSocketChannel, String>((ref, projectId) {
  return WebSocketChannel.connect(Uri.parse('wss://api.example.com/ws/projects/$projectId/whiteboard'));
});
```

**PDF viewer**

```dart
class BlueprintPdfScreen extends StatelessWidget {
  final String url; const BlueprintPdfScreen({super.key, required this.url});
  @override Widget build(BuildContext context) => SfPdfViewer.network(url);
}
```

---

## 11) Realtime presence & whiteboard persistence

* Use yjs doc per whiteboard; store updates in Redis stream; persist snapshots to Postgres `WhiteboardSnapshot` every N seconds or manual.
* Presence/cursors via ephemeral WS messages (no DB writes) keyed by userId.

---

## 12) Search & filters (Postgres)

* Create GIN index on `to_tsvector('simple', coalesce(title,'') || ' ' || coalesce(description,''))` for Task.
* Query with `plainto_tsquery` or `websearch_to_tsquery` for human syntax.

---

## 13) Notifications & emails

* Trigger on task assignment/comment/mention/overdue.
* Queue emails via BullMQ; template with React Email; throttle digests.

---

## 14) Reporting

* Per‑project burn‑down, cycle time, lead time.
* User workload by week; billable vs non‑billable if needed.
* Export CSV/XLSX; API endpoints for BI tools.

---

## 15) Deployment

* `docker-compose.yml` for app, Postgres, Redis, MinIO, ClamAV, worker.
* Migrate with Prisma; seed demo data.
* Nginx TLS; horizontal scale WS with sticky sessions or Redis adapter.

---

## 16) Roadmap (MVP → V2)

**MVP (2–3 weeks)**

* Auth, org/projects, members
* Kanban + task CRUD + comments + attachments
* Blueprints upload + preview + versioning
* Whiteboard (tldraw) with realtime cursors
* Notifications (in‑app), activity feed

**V2**

* Gantt/Timeline, Sprints
* Time tracking & reports
* Email notifications, Slack/Teams webhooks
* Blueprint annotations + per‑page pins
* Advanced permissions & project templates

---

## 17) Acceptance tests (high level)

* Task CRUD permissions by role
* Whiteboard multi‑user edit → state converges
* Blueprint upload → version increments; previous versions accessible
* Search by assignee/label/full‑text returns expected
* Notifications on mention/assignment

---

## 18) Nice‑to‑haves

* E‑sign on blueprints (per version) & approval workflow
* AI assistant: summarize project activity; suggest task breakdowns
* SLA timers and client‑facing portal (read‑only projects)

---

> Next step: I can generate a starter repository (Next.js + Prisma + Socket.IO + tldraw + S3 upload) with Docker compose and minimal UI screens for Projects, Kanban, Blueprints, and Whiteboard. Let me know and I’ll tailor it to your preferred stack if you’d rather use Laravel/NestJS or a different DB.
