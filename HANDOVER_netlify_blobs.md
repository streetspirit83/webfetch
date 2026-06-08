# Übergabe: GitHub Action Ergebnis via Netlify Blobs bereitstellen

## Kontext
Eine GitHub Action (vermutlich im Repo, das den Workflow für `altindex_toplist.json`
enthält — Pfad im Log: `/home/runner/work/Claude/Claude/altindex_toplist.json`)
schreibt aktuell eine JSON-Datei ("Wrote 10 stocks to ...") nur in den **ephemeren
Runner-Workspace**. Die Datei verschwindet nach Job-Ende und ist nirgendwo persistent
abgelegt.

**Ziel:** Das Ergebnis (die JSON-Datei mit den Top-Stocks) soll nach jedem Action-Lauf
nach **Netlify Blobs** auf der Site **`screener-discovery`**
(Site-ID: `4bc64e0d-19a9-4698-8aed-61c0ade03dce`) übertragen werden, sodass es von
dort aus dauerhaft abrufbar ist.

## Architektur (Option B: Netlify Blobs über Function-Endpoint)
1. In der **Netlify-Site `screener-discovery`** (Quellcode-Repo:
   `streetspirit83/discovery`) eine Netlify Function (HTTP-Endpoint) anlegen, die:
   - per `POST` die JSON-Daten entgegennimmt (mit Shared-Secret-Auth, z. B. Header
     `x-deploy-secret`),
   - sie via `@netlify/blobs` (`getStore`) in einen Blob-Store schreibt
     (z. B. Store-Name `"altindex"`, Key z. B. `"toplist.json"` oder mit Timestamp).
2. Die **GitHub Action** (im anderen Repo, das `altindex_toplist.json` erzeugt) bekommt
   am Ende einen zusätzlichen Step, der die fertige JSON-Datei per `curl POST` an diesen
   Function-Endpoint schickt.
3. Optional: ein zweiter Read-Endpoint (oder direkt im Frontend via `getStore`/SSR), der
   die gespeicherten Daten zur Anzeige abruft.

## Benötigte Repos für die neue Session
- `streetspirit83/discovery` (Netlify-Site-Quellcode → Function hinzufügen)
- Repo mit dem Workflow, der `altindex_toplist.json` erzeugt (Pfad-Hinweis:
  `Claude/Claude` → vermutlich Repo-Name `Claude`, ggf. unter einem anderen Owner)

> Beide Repos müssen beim Start der neuen Session im Scope ausgewählt werden, sonst
> schlagen Dateizugriffe mit "Access denied: repository not configured" fehl.

## Schritt 1 — Netlify Function im `discovery`-Repo

Datei z. B. `netlify/functions/altindex-ingest.ts`:

```typescript
import type { Context } from "@netlify/functions";
import { getStore } from "@netlify/blobs";

export default async (req: Request, context: Context) => {
  if (req.method !== "POST") {
    return new Response("Method Not Allowed", { status: 405 });
  }

  const secret = req.headers.get("x-deploy-secret");
  if (!secret || secret !== Netlify.env.get("ALTINDEX_INGEST_SECRET")) {
    return new Response("Unauthorized", { status: 401 });
  }

  const body = await req.json();

  const store = getStore("altindex");
  await store.setJSON("toplist.json", body);

  return new Response("OK", { status: 200 });
};

export const config = {
  path: "/api/altindex-ingest",
};
```

- `ALTINDEX_INGEST_SECRET` als Environment Variable auf der Netlify-Site setzen
  (z. B. über `mcp__Netlify__netlify-project-services-updater` → `manage-env-vars`,
  oder im Netlify-Dashboard).
- `@netlify/blobs` muss als Dependency im `discovery`-Repo installiert sein
  (`npm install @netlify/blobs`, falls noch nicht vorhanden).

## Schritt 2 — Read-Endpoint (optional, falls die Daten angezeigt werden sollen)

```typescript
import type { Context } from "@netlify/functions";
import { getStore } from "@netlify/blobs";

export default async (req: Request, context: Context) => {
  const store = getStore("altindex");
  const data = await store.get("toplist.json", { type: "json" });

  if (!data) return new Response("Not found", { status: 404 });

  return new Response(JSON.stringify(data), {
    headers: { "content-type": "application/json" },
  });
};

export const config = {
  path: "/api/altindex-toplist",
};
```

## Schritt 3 — Step in der GitHub Action ergänzen

Im Workflow, der aktuell `altindex_toplist.json` schreibt, am Ende:

```yaml
      - name: Push result to Netlify Blobs
        run: |
          curl -sS -X POST "https://screener-discovery.netlify.app/api/altindex-ingest" \
            -H "Content-Type: application/json" \
            -H "x-deploy-secret: ${{ secrets.ALTINDEX_INGEST_SECRET }}" \
            --data-binary @altindex_toplist.json
```

- GitHub-Secret `ALTINDEX_INGEST_SECRET` im Workflow-Repo anlegen — **gleicher Wert**
  wie die Netlify-Env-Var `ALTINDEX_INGEST_SECRET`.
- Pfad zur JSON-Datei im `curl`-Aufruf ggf. anpassen (`@altindex_toplist.json` relativ
  zum Workspace-Root, in dem der vorherige Step die Datei geschrieben hat).

## Offene Punkte für die neue Session
- [ ] Bestätigen, in welchem Repo der `altindex_toplist.json`-Workflow tatsächlich liegt
      (Owner/Repo-Name klären — Pfad deutete auf `Claude/Claude`).
- [ ] Prüfen, ob `discovery` bereits Netlify Functions nutzt (Verzeichnisstruktur,
      `netlify.toml`, vorhandene `netlify/functions/`-Ordner).
- [ ] `ALTINDEX_INGEST_SECRET` generieren und an beiden Stellen (Netlify Env Var +
      GitHub Secret) hinterlegen.
- [ ] Nach Deploy: Endpoint testen (`curl -X POST .../api/altindex-ingest ...`) und
      verifizieren, dass `store.get("toplist.json")` die Daten liefert.
- [ ] Workflow-Step einbauen, committen, Action manuell auslösen und Ergebnis in
      Netlify Blobs (z. B. via Read-Endpoint) verifizieren.

## Site-Infos
- Netlify Site: `screener-discovery`
- Site-ID: `4bc64e0d-19a9-4698-8aed-61c0ade03dce`
- Vermutete Live-URL: `https://screener-discovery.netlify.app`
  (in neuer Session via `mcp__Netlify__netlify-project-services-reader` →
  `get-project` mit der Site-ID verifizieren)
