# Paperclip QA — Combined Platform Plan

> **Vision**: An AI agent orchestration platform where a company owns a QA team of AI agents. Each agent has PRISM skills. Projects are linked to codebases. One click runs the full test pipeline.

---

## Background

This plan combines two repositories:

- **[Paperclip](https://github.com/paperclipai/paperclip)** — Open-source AI agent orchestration platform providing company structure, budgets, governance, and task coordination for autonomous agent workflows (Claude Code, Cursor, OpenClaw, Gemini, etc.)
- **[ARIAQA / PRISM](https://github.com/SauNu84/ariaqa)** — AI-native testing methodology with 7 personas × 10 dimensions × 10 stress axes, packaged as 11 Claude Code slash commands

The integration makes **PRISM a first-class task type** inside Paperclip's orchestration engine.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│                  Paperclip UI                   │
│  Projects ──► Select Agent ──► Run QA ──► Report│
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│           QA Orchestrator Service               │
│  Phase 1: PREPARE  → Phase 2: DISCOVER          │
│  Phase 3: STRUCTURE→ Phase 4: AUTOMATE          │
│  Phase 5: EXECUTE  → Phase 6: REPORT            │
└──────┬──────────────────────────────┬───────────┘
       │                              │
┌──────▼──────────┐        ┌─────────▼──────────┐
│  Agent Adapters │        │   Project Connector │
│  Claude Code    │        │   GitHub API        │
│  Cursor         │        │   Local FileSystem  │
│  OpenClaw       │        │   Webhook triggers  │
│  Gemini         │        └────────────────────┘
└─────────────────┘
       │
┌──────▼──────────────────────────────────────────┐
│  Existing Paperclip Infrastructure              │
│  DB (Drizzle) │ Budget Engine │ Activity Log    │
│  WebSocket    │ Auth          │ Storage (S3)    │
└─────────────────────────────────────────────────┘
```

---

## New Database Entities

### 1. Projects Table

```ts
// packages/db/src/schema/projects.ts
export const projects = pgTable('projects', {
  id:         uuid().primaryKey().defaultRandom(),
  companyId:  uuid().notNull().references(() => companies.id),
  name:       text().notNull(),
  sourceType: text().notNull(), // 'github' | 'local'
  githubUrl:  text(),           // https://github.com/org/repo
  localPath:  text(),           // /Users/...
  branch:     text().default('main'),
  config:     jsonb(),          // PRISM config overrides
  createdAt:  timestamp().defaultNow(),
});
```

### 2. QA Runs Table

```ts
export const qaRuns = pgTable('qa_runs', {
  id:          uuid().primaryKey().defaultRandom(),
  projectId:   uuid().notNull().references(() => projects.id),
  agentId:     uuid().notNull().references(() => agents.id),
  companyId:   uuid().notNull(),
  mode:        text().notNull(), // 'orchestrated' | 'standalone'
  phase:       text(),           // current PRISM phase
  status:      text().notNull(), // 'pending'|'running'|'done'|'failed'
  gate:        text(),           // 'SHIP'|'CONDITIONAL'|'BLOCK'
  scores:      jsonb(),          // { dimension: score } map
  startedAt:   timestamp(),
  completedAt: timestamp(),
  totalCost:   numeric(),
});
```

### 3. QA Artifacts Table

```ts
export const qaArtifacts = pgTable('qa_artifacts', {
  id:        uuid().primaryKey().defaultRandom(),
  qaRunId:   uuid().notNull().references(() => qaRuns.id),
  phase:     text().notNull(),  // 'discover'|'gen'|'exec'|'report'
  type:      text().notNull(),  // 'script'|'result'|'html_report'|'manifest'
  path:      text(),            // storage path
  content:   text(),            // inline content for small artifacts
  createdAt: timestamp().defaultNow(),
});
```

---

## New Services

### QA Orchestrator Service

```ts
// server/src/services/qa-orchestrator.ts
export class QAOrchestratorService {
  async startRun(projectId: string, agentId: string, mode: 'orchestrated' | 'standalone') {
    const run = await db.insert(qaRuns).values({ projectId, agentId, mode, status: 'pending' });

    if (mode === 'orchestrated') {
      // Spawn 6 sequential tasks, each assigned to the selected agent
      await this.runPhase(run.id, 'PREPARE');   // reads codebase
      await this.runPhase(run.id, 'DISCOVER');  // 7 personas generate test ideas
      await this.runPhase(run.id, 'STRUCTURE'); // classify into 10 dimensions
      await this.runPhase(run.id, 'AUTOMATE');  // generate test scripts
      await this.runPhase(run.id, 'EXECUTE');   // run tests, score dimensions
      await this.runPhase(run.id, 'REPORT');    // HTML report + release gate
    } else {
      // Standalone: single task runs full /qc-pipeline
      await this.runFullPipeline(run.id);
    }
  }

  private async runPhase(runId: string, phase: PRISMPhase) {
    // Creates a Paperclip task → assigned to agent → agent executes PRISM skill
    await taskService.create({
      title: `[QA] ${phase} — ${project.name}`,
      type: 'qa_phase',
      metadata: { runId, phase, prismCommand: phaseToCommand[phase] },
      agentId,
      budgetLimit: phaseBudgets[phase],
    });
  }
}

const phaseToCommand: Record<PRISMPhase, string> = {
  PREPARE:   '/qc-run',
  DISCOVER:  '/qc-discover',
  STRUCTURE: '/qc-review',
  AUTOMATE:  '/qc-gen',
  EXECUTE:   '/qc-exec',
  REPORT:    '/qc-hub',
};
```

### Project Connector Service

```ts
// server/src/services/project-connector.ts
export class ProjectConnectorService {
  async syncFromGitHub(project: Project) {
    // Clone/pull repo to temp worktree
    // Index files for PRISM context
    // Set up webhook for auto-trigger on push
  }

  async getCodebaseContext(project: Project): Promise<string> {
    // Returns file tree + key file contents for PRISM PREPARE phase
  }

  async setupWebhook(project: Project) {
    // GitHub webhook → auto-trigger QA run on PR/push
  }
}
```

---

## New API Routes

```ts
// server/src/routes/projects.ts
router.get('/projects',          listProjects);
router.post('/projects',         createProject);
router.get('/projects/:id',      getProject);
router.delete('/projects/:id',   deleteProject);

// server/src/routes/qa-runs.ts
router.post('/projects/:id/qa-runs',  startQARun);   // trigger run
router.get('/projects/:id/qa-runs',   listQARuns);   // history
router.get('/qa-runs/:id',            getQARun);     // run details + scores
router.get('/qa-runs/:id/report',     getReport);    // HTML report
router.get('/qa-runs/:id/artifacts',  getArtifacts); // test scripts, results
router.post('/qa-runs/:id/cancel',    cancelRun);
```

---

## Agent Adapter Extension

Each adapter gets PRISM skill awareness:

```ts
// packages/adapter-utils/src/qa-skills.ts
export const PRISM_SKILLS = {
  'qc-pipeline': {
    command: '/qc-pipeline',
    description: 'Full PRISM quality cycle: discover → generate → execute → report',
    phases: ['PREPARE', 'DISCOVER', 'STRUCTURE', 'AUTOMATE', 'EXECUTE', 'REPORT'],
  },
  'qc-discover': { command: '/qc-discover', description: '7 persona test discovery' },
  'qc-gen':      { command: '/qc-gen',      description: 'Generate executable tests' },
  'qc-exec':     { command: '/qc-exec',     description: 'Run tests + dimension scoring' },
};

// Each adapter declares which PRISM skills it supports
export interface AgentAdapter {
  supportedSkills: (keyof typeof PRISM_SKILLS)[];
}
```

---

## New UI Pages

### 1. Projects List (`/projects`)
- Table of projects with source type badge (GitHub / Local)
- Last QA run status + release gate (SHIP / CONDITIONAL / BLOCK)
- "New Project" button → wizard for GitHub URL or local path

### 2. Project Detail (`/projects/:id`)
- Code source info, branch, last sync
- **"Run QA"** button → modal to select:
  - Agent (dropdown of available agents in company)
  - Mode: `Orchestrated` (6 phases as tasks) vs `Standalone` (single task)
  - PRISM config overrides (personas to include, dimensions to focus)
- QA run history table

### 3. QA Run Detail (`/qa-runs/:id`)
- Phase progress stepper (PREPARE → DISCOVER → STRUCTURE → AUTOMATE → EXECUTE → REPORT)
- Live WebSocket updates as agent completes each phase
- Dimension scores radar chart (10 axes)
- Release gate banner: SHIP / CONDITIONAL / BLOCK
- Artifact downloads (test scripts, results JSON)

### 4. Inline HTML Report (`/qa-runs/:id/report`)
- Renders PRISM-generated HTML report in iframe
- Side panel with cost breakdown, agent used, duration

---

## Data Flow — User Journey

```
1. User creates Project
   └── Links GitHub repo or local path
   └── Paperclip clones/indexes codebase

2. User clicks "Run QA"
   └── Selects agent (e.g., Claude Code)
   └── Selects mode (Orchestrated)
   └── Budget auto-estimated by phase

3. Orchestrator creates 6 Tasks
   └── Each task assigned to selected agent
   └── Budget enforced per phase

4. Agent executes PRISM phases
   PREPARE   → reads codebase context
   DISCOVER  → 7 personas generate test ideas
   STRUCTURE → classify + prioritize
   AUTOMATE  → generates test scripts
   EXECUTE   → runs tests, scores 10 dimensions
   REPORT    → HTML report + release gate decision

5. Results saved as QA Artifacts
   └── Scores stored in qaRuns.scores
   └── HTML report stored in storage (S3/local)
   └── Activity log entry created

6. UI shows real-time progress via WebSocket
   └── Final gate: SHIP / CONDITIONAL / BLOCK
   └── GitHub PR comment posted (optional)
```

---

## Implementation Phases

| Phase | Scope | Key Work |
|---|---|---|
| **P1 — Foundation** | DB + API | New schema tables, migrations, REST routes for projects + qa-runs |
| **P2 — Orchestrator** | Server | `QAOrchestratorService`, phase→task mapping, budget per phase |
| **P3 — Project Connector** | Server | GitHub API integration, local path indexing, webhook support |
| **P4 — UI** | Frontend | Projects page, QA run wizard, phase stepper, dimension radar chart |
| **P5 — Agent Skills** | Adapters | PRISM skill definitions in each adapter, skill capability declaration |
| **P6 — Polish** | Full stack | GitHub PR comments, auto-trigger on push, historical score trending |

---

## Key Design Decisions

1. **PRISM phases = Paperclip tasks** — reuses all existing task infrastructure (budget, activity log, assignment, WebSocket updates)
2. **Agents declare skill support** — not all adapters support all PRISM commands; UI only shows compatible agents per skill
3. **Standalone mode** — for simple use cases, runs `/qc-pipeline` as a single task (no phase breakdown)
4. **Budget enforcement** — each PRISM phase has estimated token cost; Paperclip's existing budget engine hard-stops runaway runs
5. **Artifact storage** — reuses Paperclip's existing S3/local storage abstraction for HTML reports and test scripts
6. **GitHub webhooks** — optional auto-trigger on PR open/push → runs `/qc-run` (lightweight) and posts gate result as PR comment

---

## Release Gate Reference

| Gate | Condition |
|---|---|
| **SHIP** | All 10 dims ≥ 70%, 7/10 ≥ 85%, 0 P0 failures |
| **CONDITIONAL** | Some dims 70–84%, P0 clear, P1 documented |
| **BLOCK** | Any dim < 70% OR P0 failure exists |

---

## PRISM Dimension Reference

| # | Dimension | Focus |
|---|---|---|
| 1 | UI/UX | User interface and experience |
| 2 | API | Endpoint correctness and contracts |
| 3 | Performance | Speed, throughput, resource usage |
| 4 | Security | Auth, injection, data exposure |
| 5 | Data Integrity | Correctness, consistency, persistence |
| 6 | Infrastructure | Deployment, scaling, reliability |
| 7 | Edge Cases | Boundary conditions, error paths |
| 8 | Accessibility | WCAG compliance, keyboard, screen readers |
| 9 | Compliance & Privacy | GDPR, data handling, regulations |
| 10 | Observability | Logging, tracing, alerting |
