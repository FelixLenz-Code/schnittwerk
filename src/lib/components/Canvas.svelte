<script lang="ts">
  import { editor, regBracketPath } from "../editor.svelte";
  import { aabb, boxTransform, center, corners, fmt, fromLocal, rotate, toLocal, type AABB } from "../geometry";
  import type { PathObj, ShapeTool, Vec2 } from "../types";
  import { t } from "../i18n.svelte";
  import { contextMenu } from "./ContextMenu.svelte";
  import { defaultSpec, makeFreehand, makeLine, makeShape, naturalAspect, refreshShape, shapePath } from "../shapes";
  import { createText } from "../text.svelte";
  import { brush } from "../brush.svelte";
  import { perspective } from "../perspective.svelte";
  import { key, nodes, type NodeKey } from "../nodes.svelte";
  import { nearestSegment, type PNode } from "../pathdata";

  type Drag =
    | { kind: "pan"; sx: number; sy: number; panX: number; panY: number }
    | { kind: "move"; start: Vec2; orig: Map<string, Vec2>; moved: boolean; axisLock: boolean; box0: AABB | null; targets: Targets }
    | { kind: "scale"; id: string; hx: number; hy: number; w0: number; h0: number; anchor: Vec2; rot: number; moved: boolean; free: boolean }
    | { kind: "rotate"; id: string; c: Vec2; a0: number; rot0: number; moved: boolean }
    | { kind: "gscale"; hx: number; hy: number; box0: AABB; anchor: Vec2; orig: Map<string, Snap>; moved: boolean }
    | { kind: "grotate"; c: Vec2; a0: number; delta: number; box0: AABB; orig: Map<string, Snap>; moved: boolean }
    | { kind: "marquee"; start: Vec2; cur: Vec2; additive: boolean }
    | { kind: "draw"; shape: ShapeTool; start: Vec2; cur: Vec2; targets: Targets }
    | { kind: "line"; start: Vec2; cur: Vec2; targets: Targets }
    | { kind: "pen"; pts: Vec2[] }
    | { kind: "guide"; axis: "v" | "h"; i: number; targets: Targets }
    | { kind: "brush"; id: string }
    | { kind: "persp"; i: number }
    | { kind: "nodes"; start: Vec2; orig: Map<NodeKey, PNode>; moved: boolean }
    | { kind: "nodeh"; k: NodeKey; side: "cin" | "cout"; moved: boolean }
    | { kind: "nodeMarquee"; start: Vec2; cur: Vec2; additive: boolean };

  type Targets = { xs: number[]; ys: number[] };
  /** Box of an object before a group transform. */
  type Snap = { x: number; y: number; w: number; h: number; rot: number };

  let svg: SVGSVGElement;
  let drag = $state<Drag | null>(null);
  let spaceDown = $state(false);
  /** Snap lines shown while dragging (mm), null = none. */
  let snapLine = $state<{ x: number | null; y: number | null }>({ x: null, y: null });

  const SHAPE_TOOLS: ShapeTool[] = ["rect", "ellipse", "polygon", "star", "heart"];
  const isShapeTool = (t: string): t is ShapeTool => (SHAPE_TOOLS as string[]).includes(t);

  const z = $derived(editor.view.zoom);
  const px = (n: number) => n / z; // screen px → mm

  function toWorld(e: { clientX: number; clientY: number }): Vec2 {
    const r = svg.getBoundingClientRect();
    return { x: (e.clientX - r.left - editor.view.panX) / z, y: (e.clientY - r.top - editor.view.panY) / z };
  }

  function pathTransform(o: PathObj) {
    const [bx, by, bw, bh] = o.bbox;
    return `${boxTransform(o)} scale(${o.w / (bw || 1)} ${o.h / (bh || 1)}) translate(${-bx} ${-by})`;
  }

  // ---------- snapping ----------

  const SNAP_PX = 6;

  /** Edges and centres of the mat, guides and other objects. */
  function snapTargets(exclude: Set<string> = new Set()): Targets {
    const xs = [0, editor.mat.w / 2, editor.mat.w, ...editor.guides.v];
    const ys = [0, editor.mat.h / 2, editor.mat.h, ...editor.guides.h];
    const r = editor.regmarks;
    if (r) {
      xs.push(r.originX, r.originX + r.width);
      ys.push(r.originY, r.originY + r.length);
    }
    for (const o of editor.objects) {
      if (!o.visible || exclude.has(o.id)) continue;
      const b = aabb([o])!;
      xs.push(b.x0, (b.x0 + b.x1) / 2, b.x1);
      ys.push(b.y0, (b.y0 + b.y1) / 2, b.y1);
    }
    return { xs, ys };
  }

  /** Smallest correction that puts one of `cands` onto a target, within SNAP_PX. */
  function snapAxis(cands: number[], targets: number[]): { d: number; at: number } | null {
    let best: { d: number; at: number } | null = null;
    const tol = SNAP_PX / z;
    for (const c of cands)
      for (const t of targets) {
        const d = t - c;
        if (Math.abs(d) <= tol && (!best || Math.abs(d) < Math.abs(best.d))) best = { d, at: t };
      }
    return best;
  }

  /** Snaps a point (drawing tools); Alt turns snapping off. */
  function snapPoint(p: Vec2, t: Targets, e: { altKey: boolean }): Vec2 {
    if (!editor.snap || e.altKey) {
      snapLine = { x: null, y: null };
      return p;
    }
    const sx = snapAxis([p.x], t.xs), sy = snapAxis([p.y], t.ys);
    snapLine = { x: sx?.at ?? null, y: sy?.at ?? null };
    return { x: p.x + (sx?.d ?? 0), y: p.y + (sy?.d ?? 0) };
  }

  function guidesChanged() {
    editor.dirty = true;
    editor.rev++;
  }

  // ---------- pointer handling ----------

  function onPointerDown(e: PointerEvent) {
    svg.setPointerCapture(e.pointerId);
    const p = toWorld(e);
    const target = e.target as Element;

    if (e.button === 1 || editor.tool === "pan" || spaceDown) {
      drag = { kind: "pan", sx: e.clientX, sy: e.clientY, panX: editor.view.panX, panY: editor.view.panY };
      return;
    }
    if (e.button !== 0) return;

    // Guides: drag a new one out of a ruler, or move an existing one.
    const ruler = target.closest("[data-ruler]")?.getAttribute("data-ruler") as "v" | "h" | null | undefined;
    const guide = target.closest("[data-guide]")?.getAttribute("data-guide");
    if (ruler || guide) {
      let axis: "v" | "h", i: number;
      if (guide) {
        const [a, n] = guide.split(":");
        axis = a as "v" | "h";
        i = Number(n);
      } else {
        axis = ruler!;
        const list = editor.guides[axis];
        list.push(axis === "v" ? p.x : p.y);
        i = list.length - 1;
      }
      drag = { kind: "guide", axis, i, targets: snapTargets() };
      return;
    }

    // Node editing: nodes, handles, or a marquee to select nodes.
    if (nodes.objId) {
      const hk = target.closest("[data-nh]")?.getAttribute("data-nh");
      if (hk) {
        const [si, ni, side] = hk.split(":");
        drag = { kind: "nodeh", k: key(+si, +ni), side: side as "cin" | "cout", moved: false };
        return;
      }
      const nk = target.closest("[data-node]")?.getAttribute("data-node");
      if (nk) {
        if (e.shiftKey) nodes.sel = nodes.sel.includes(nk) ? nodes.sel.filter((k) => k !== nk) : [...nodes.sel, nk];
        else if (!nodes.sel.includes(nk)) nodes.sel = [nk];
        const orig = new Map(nodes.sel.map((k) => [k, $state.snapshot(nodes.node(k)!) as PNode]));
        drag = { kind: "nodes", start: nodes.fromWorld(p), orig, moved: false };
        return;
      }
      drag = { kind: "nodeMarquee", start: p, cur: p, additive: e.shiftKey };
      return;
    }

    // Perspective correction: only the four corner handles react.
    if (perspective.objId) {
      const h = target.closest("[data-persp]")?.getAttribute("data-persp");
      if (h !== null && h !== undefined) drag = { kind: "persp", i: Number(h) };
      return;
    }

    // Eraser / paint brush on the selected image (trace panel).
    if (brush.mode && !brush.busy && brushTarget) {
      const img = brushTarget;
      const a = editor.images[img.imageId];
      if (a) {
        const l = toLocal(img, p);
        brush.stroke = [{ x: (l.x / img.w) * a.pxW, y: (l.y / img.h) * a.pxH }];
        drag = { kind: "brush", id: img.id };
      }
      return;
    }

    // Color picking for the trace panel.
    if (editor.picking && editor.tracePreview) {
      const o = editor.byId(editor.tracePreview.objId);
      if (o?.type === "image") {
        const a = editor.images[o.imageId];
        const l = toLocal(o, p);
        if (a && l.x >= 0 && l.y >= 0 && l.x <= o.w && l.y <= o.h) {
          editor.picking((l.x / o.w) * a.pxW, (l.y / o.h) * a.pxH);
        }
      }
      editor.picking = null;
      return;
    }

    if (editor.tool === "text") {
      createText(p);
      editor.tool = "select";
      return;
    }

    if (isShapeTool(editor.tool)) {
      const targets = snapTargets();
      const q = snapPoint(p, targets, e);
      drag = { kind: "draw", shape: editor.tool, start: q, cur: q, targets };
      return;
    }
    if (editor.tool === "line") {
      const targets = snapTargets();
      const q = snapPoint(p, targets, e);
      drag = { kind: "line", start: q, cur: q, targets };
      return;
    }
    if (editor.tool === "pen") {
      drag = { kind: "pen", pts: [p] };
      return;
    }

    const handle = target.closest("[data-handle]")?.getAttribute("data-handle");
    if (handle && editor.selected.length === 1) {
      const o = editor.selected[0];
      if (o.locked) return;
      if (handle === "rot") {
        const c = center(o);
        drag = { kind: "rotate", id: o.id, c, a0: Math.atan2(p.y - c.y, p.x - c.x), rot0: o.rot, moved: false };
      } else {
        const [hx, hy] = handle.split(",").map(Number);
        const c = center(o);
        const off = rotate({ x: (-hx * o.w) / 2, y: (-hy * o.h) / 2 }, o.rot);
        drag = {
          kind: "scale", id: o.id, hx, hy, w0: o.w, h0: o.h, rot: o.rot, moved: false, free: e.shiftKey,
          anchor: { x: c.x + off.x, y: c.y + off.y },
        };
      }
      return;
    }

    // Several objects: the handles of the common frame scale / rotate them together.
    if (handle && editor.selected.length > 1) {
      const movable = editor.selected.filter((o) => !o.locked);
      const box0 = aabb(movable);
      if (!box0) return;
      const orig = new Map(movable.map((o) => [o.id, { x: o.x, y: o.y, w: o.w, h: o.h, rot: o.rot }]));
      if (handle === "rot") {
        const c = { x: (box0.x0 + box0.x1) / 2, y: (box0.y0 + box0.y1) / 2 };
        drag = { kind: "grotate", c, a0: Math.atan2(p.y - c.y, p.x - c.x), delta: 0, box0, orig, moved: false };
      } else {
        const [hx, hy] = handle.split(",").map(Number);
        const pick = (h: number, a: number, b: number) => (h === 0 ? (a + b) / 2 : h > 0 ? a : b);
        drag = { kind: "gscale", hx, hy, box0, orig, moved: false, anchor: { x: pick(hx, box0.x0, box0.x1), y: pick(hy, box0.y0, box0.y1) } };
      }
      return;
    }

    const objId = target.closest("[data-obj]")?.getAttribute("data-obj");
    const obj = objId ? editor.byId(objId) : undefined;
    // An empty spot inside the frame of several selected objects moves them all.
    const inMulti = !obj && !e.shiftKey && multiBox && p.x >= multiBox.x0 && p.x <= multiBox.x1 && p.y >= multiBox.y0 && p.y <= multiBox.y1;
    if (inMulti) {
      const movable = editor.selected.filter((o) => !o.locked);
      const orig = new Map(movable.map((o) => [o.id, { x: o.x, y: o.y }]));
      drag = { kind: "move", start: p, orig, moved: false, axisLock: false, box0: aabb(movable), targets: snapTargets(new Set(orig.keys())) };
      return;
    }
    if (obj && !obj.locked) {
      const unit = editor.expandGroups([obj.id]);
      if (e.shiftKey) {
        editor.selection = editor.selection.includes(obj.id)
          ? editor.selection.filter((id) => !unit.includes(id))
          : [...new Set([...editor.selection, ...unit])];
      } else if (!editor.selection.includes(obj.id)) {
        editor.selection = unit;
      }
      const movable = editor.selected.filter((o) => !o.locked);
      const orig = new Map(movable.map((o) => [o.id, { x: o.x, y: o.y }]));
      drag = { kind: "move", start: p, orig, moved: false, axisLock: false, box0: aabb(movable), targets: snapTargets(new Set(orig.keys())) };
      return;
    }

    drag = { kind: "marquee", start: p, cur: p, additive: e.shiftKey };
    if (!e.shiftKey) editor.selection = [];
  }

  function onPointerMove(e: PointerEvent) {
    const p = toWorld(e);
    editor.cursor = p;
    if (!drag) return;

    switch (drag.kind) {
      case "pan":
        editor.view.panX = drag.panX + e.clientX - drag.sx;
        editor.view.panY = drag.panY + e.clientY - drag.sy;
        break;

      case "move": {
        let dx = p.x - drag.start.x, dy = p.y - drag.start.y;
        if (!drag.moved) {
          if (Math.hypot(dx, dy) * z < 3) return;
          editor.checkpoint("Verschieben");
          drag.moved = true;
        }
        if (e.shiftKey) Math.abs(dx) > Math.abs(dy) ? (dy = 0) : (dx = 0);
        snapLine = { x: null, y: null };
        if (!e.altKey && drag.box0) {
          const b = drag.box0;
          const lockX = e.shiftKey && dx === 0, lockY = e.shiftKey && dy === 0;
          // Guides, mat and other objects first, otherwise the grid.
          const sx = editor.snap && !lockX ? snapAxis([b.x0 + dx, (b.x0 + b.x1) / 2 + dx, b.x1 + dx], drag.targets.xs) : null;
          const sy = editor.snap && !lockY ? snapAxis([b.y0 + dy, (b.y0 + b.y1) / 2 + dy, b.y1 + dy], drag.targets.ys) : null;
          const g = editor.gridStep;
          if (sx) dx += sx.d;
          else if (editor.gridSnap && !lockX) dx = Math.round((b.x0 + dx) / g) * g - b.x0;
          if (sy) dy += sy.d;
          else if (editor.gridSnap && !lockY) dy = Math.round((b.y0 + dy) / g) * g - b.y0;
          snapLine = { x: sx?.at ?? null, y: sy?.at ?? null };
        }
        for (const o of editor.selected) {
          const s = drag.orig.get(o.id);
          if (s) {
            o.x = s.x + dx;
            o.y = s.y + dy;
          }
        }
        break;
      }

      case "scale": {
        const o = editor.byId(drag.id);
        if (!o) return;
        if (!drag.moved) {
          editor.checkpoint("Größe ändern");
          drag.moved = true;
        }
        const v = rotate({ x: p.x - drag.anchor.x, y: p.y - drag.anchor.y }, -drag.rot);
        let w = drag.w0, h = drag.h0;
        const corner = drag.hx !== 0 && drag.hy !== 0;
        if (corner && !e.shiftKey) {
          // Proportional: project the drag onto the box diagonal.
          const dir = { x: drag.hx * drag.w0, y: drag.hy * drag.h0 };
          const s = Math.max(0.01, (v.x * dir.x + v.y * dir.y) / (dir.x * dir.x + dir.y * dir.y));
          w = drag.w0 * s;
          h = drag.h0 * s;
        } else {
          if (drag.hx !== 0) w = Math.max(0.5, v.x * drag.hx);
          if (drag.hy !== 0) h = Math.max(0.5, v.y * drag.hy);
        }
        const off = rotate({ x: (drag.hx * w) / 2, y: (drag.hy * h) / 2 }, drag.rot);
        const c = { x: drag.anchor.x + off.x, y: drag.anchor.y + off.y };
        o.w = w;
        o.h = h;
        o.x = c.x - w / 2;
        o.y = c.y - h / 2;
        break;
      }

      case "rotate": {
        const o = editor.byId(drag.id);
        if (!o) return;
        if (!drag.moved) {
          editor.checkpoint("Drehen");
          drag.moved = true;
        }
        let r = drag.rot0 + ((Math.atan2(p.y - drag.c.y, p.x - drag.c.x) - drag.a0) * 180) / Math.PI;
        if (e.shiftKey) r = Math.round(r / 15) * 15;
        else if (editor.gridSnap && !e.altKey) r = Math.round(r / editor.rotStep) * editor.rotStep;
        o.rot = ((r % 360) + 360) % 360;
        break;
      }

      case "gscale": {
        const b = drag.box0;
        const w0 = Math.max(1e-6, b.x1 - b.x0), h0 = Math.max(1e-6, b.y1 - b.y0);
        if (!drag.moved) {
          editor.checkpoint("Größe ändern");
          drag.moved = true;
        }
        const v = { x: p.x - drag.anchor.x, y: p.y - drag.anchor.y };
        let sx = 1, sy = 1;
        if (drag.hx !== 0 && drag.hy !== 0 && !e.shiftKey) {
          // Proportional: project the drag onto the frame diagonal.
          const dir = { x: drag.hx * w0, y: drag.hy * h0 };
          sx = sy = Math.max(0.01, (v.x * dir.x + v.y * dir.y) / (dir.x * dir.x + dir.y * dir.y));
        } else {
          if (drag.hx !== 0) sx = Math.max(0.01, (v.x * drag.hx) / w0);
          if (drag.hy !== 0) sy = Math.max(0.01, (v.y * drag.hy) / h0);
        }
        for (const o of editor.selected) {
          const s0 = drag.orig.get(o.id);
          if (!s0) continue;
          const cx = drag.anchor.x + (s0.x + s0.w / 2 - drag.anchor.x) * sx;
          const cy = drag.anchor.y + (s0.y + s0.h / 2 - drag.anchor.y) * sy;
          // Rotated objects get the frame's stretch along their own axes
          // (exact for uniform scaling and for multiples of 90°).
          const cs = Math.cos((s0.rot * Math.PI) / 180), sn = Math.sin((s0.rot * Math.PI) / 180);
          const w = Math.max(0.1, s0.w * Math.hypot(cs * sx, sn * sy));
          const h = Math.max(0.1, s0.h * Math.hypot(sn * sx, cs * sy));
          o.w = w;
          o.h = h;
          o.x = cx - w / 2;
          o.y = cy - h / 2;
        }
        break;
      }

      case "grotate": {
        if (!drag.moved) {
          editor.checkpoint("Drehen");
          drag.moved = true;
        }
        let d = ((Math.atan2(p.y - drag.c.y, p.x - drag.c.x) - drag.a0) * 180) / Math.PI;
        if (e.shiftKey) d = Math.round(d / 15) * 15;
        else if (editor.gridSnap && !e.altKey) d = Math.round(d / editor.rotStep) * editor.rotStep;
        drag.delta = d;
        for (const o of editor.selected) {
          const s0 = drag.orig.get(o.id);
          if (!s0) continue;
          const c = rotate({ x: s0.x + s0.w / 2 - drag.c.x, y: s0.y + s0.h / 2 - drag.c.y }, d);
          o.x = drag.c.x + c.x - s0.w / 2;
          o.y = drag.c.y + c.y - s0.h / 2;
          o.rot = (((s0.rot + d) % 360) + 360) % 360;
        }
        break;
      }

      case "marquee":
        drag.cur = p;
        break;

      case "draw":
        drag.cur = snapPoint(p, drag.targets, e);
        break;

      case "line": {
        let q = p;
        if (e.shiftKey) {
          // Angles in 15° steps.
          const a = Math.round(Math.atan2(p.y - drag.start.y, p.x - drag.start.x) / (Math.PI / 12)) * (Math.PI / 12);
          const len = Math.hypot(p.x - drag.start.x, p.y - drag.start.y);
          q = { x: drag.start.x + Math.cos(a) * len, y: drag.start.y + Math.sin(a) * len };
          snapLine = { x: null, y: null };
        } else {
          q = snapPoint(p, drag.targets, e);
        }
        drag.cur = q;
        break;
      }

      case "pen": {
        const last = drag.pts[drag.pts.length - 1];
        if (Math.hypot(p.x - last.x, p.y - last.y) > px(1.5)) drag.pts.push(p);
        break;
      }

      case "guide": {
        const list = editor.guides[drag.axis];
        let v = drag.axis === "v" ? p.x : p.y;
        const s = editor.snap && !e.altKey ? snapAxis([v], drag.axis === "v" ? drag.targets.xs : drag.targets.ys) : null;
        if (s) v = s.at;
        list[drag.i] = Math.round(v * 100) / 100;
        break;
      }

      case "nodes": {
        const q = nodes.fromWorld(p);
        let dx = q.x - drag.start.x, dy = q.y - drag.start.y;
        if (!drag.moved) {
          if (Math.hypot(p.x - nodes.toWorld(drag.start).x, p.y - nodes.toWorld(drag.start).y) * z < 3) return;
          editor.checkpoint("Knoten bearbeiten");
          drag.moved = true;
        }
        if (e.shiftKey) Math.abs(dx) > Math.abs(dy) ? (dy = 0) : (dx = 0);
        nodes.moveSelected(drag.orig, dx, dy);
        break;
      }

      case "nodeh": {
        if (!drag.moved) {
          editor.checkpoint("Knoten bearbeiten");
          drag.moved = true;
          // Alt: move this handle on its own (makes a corner).
          const n = nodes.node(drag.k);
          if (n && e.altKey) n.smooth = false;
        }
        nodes.moveHandle(drag.k, drag.side, nodes.fromWorld(p));
        break;
      }

      case "nodeMarquee":
        drag.cur = p;
        break;

      case "persp": {
        const img = perspImg;
        const a = img ? editor.images[img.imageId] : undefined;
        if (!img || !a) return;
        const l = toLocal(img, p);
        perspective.pts[drag.i] = {
          x: Math.min(a.pxW, Math.max(0, (l.x / img.w) * a.pxW)),
          y: Math.min(a.pxH, Math.max(0, (l.y / img.h) * a.pxH)),
        };
        break;
      }

      case "brush": {
        const img = editor.byId(drag.id);
        if (img?.type !== "image") return;
        const a = editor.images[img.imageId];
        if (!a) return;
        const l = toLocal(img, p);
        const q = { x: (l.x / img.w) * a.pxW, y: (l.y / img.h) * a.pxH };
        const last = brush.stroke[brush.stroke.length - 1];
        if (!last || Math.hypot(q.x - last.x, q.y - last.y) > 0.5) brush.stroke.push(q);
        break;
      }
    }
  }

  function onPointerUp(e: PointerEvent) {
    svg.releasePointerCapture(e.pointerId);
    snapLine = { x: null, y: null };
    if (drag?.kind === "guide") {
      // Dropped back onto the ruler: remove it.
      const r = svg.getBoundingClientRect();
      const onRuler = drag.axis === "v" ? e.clientX - r.left < RULER : e.clientY - r.top < RULER;
      if (onRuler) editor.guides[drag.axis].splice(drag.i, 1);
      guidesChanged();
    } else if (drag?.kind === "scale" && drag.moved) {
      const o = editor.byId(drag.id);
      if (o?.type === "path") refreshShape(o);
    } else if (drag?.kind === "gscale" && drag.moved) {
      for (const id of drag.orig.keys()) {
        const o = editor.byId(id);
        if (o?.type === "path") refreshShape(o);
      }
    } else if (drag?.kind === "line") {
      if (Math.hypot(drag.cur.x - drag.start.x, drag.cur.y - drag.start.y) * z > 3) {
        editor.add([makeLine(drag.start, drag.cur)], true, "Zeichnen");
        editor.tool = "select";
      }
    } else if (drag?.kind === "pen") {
      const pts = drag.pts;
      if (pts.length > 2) {
        const first = pts[0], last = pts[pts.length - 1];
        const close = pts.length > 8 && Math.hypot(first.x - last.x, first.y - last.y) < px(12);
        const o = makeFreehand(pts, close, Math.max(0.1, px(1.2)));
        if (o) editor.add([o], true, "Zeichnen");
      }
    } else if (drag?.kind === "nodeMarquee") {
      const x0 = Math.min(drag.start.x, drag.cur.x), x1 = Math.max(drag.start.x, drag.cur.x);
      const y0 = Math.min(drag.start.y, drag.cur.y), y1 = Math.max(drag.start.y, drag.cur.y);
      if ((x1 - x0) * z > 3 || (y1 - y0) * z > 3) {
        const hit: NodeKey[] = [];
        nodes.subs.forEach((s, si) =>
          s.nodes.forEach((n, ni) => {
            const w = nodes.toWorld(n);
            if (w.x >= x0 && w.x <= x1 && w.y >= y0 && w.y <= y1) hit.push(key(si, ni));
          }),
        );
        nodes.sel = drag.additive ? [...new Set([...nodes.sel, ...hit])] : hit;
      } else if (!drag.additive) {
        nodes.sel = [];
      }
    } else if (drag?.kind === "brush") {
      const img = editor.byId(drag.id);
      if (img?.type === "image") brush.commit(img);
    } else if (drag?.kind === "marquee") {
      const x0 = Math.min(drag.start.x, drag.cur.x), x1 = Math.max(drag.start.x, drag.cur.x);
      const y0 = Math.min(drag.start.y, drag.cur.y), y1 = Math.max(drag.start.y, drag.cur.y);
      if ((x1 - x0) * z > 3 || (y1 - y0) * z > 3) {
        const hit = editor.objects
          .filter((o) => o.visible && !o.locked)
          .filter((o) => {
            const b = aabb([o])!;
            return b.x0 >= x0 && b.x1 <= x1 && b.y0 >= y0 && b.y1 <= y1;
          })
          .map((o) => o.id);
        const unit = editor.expandGroups(hit);
        editor.selection = drag.additive ? [...new Set([...editor.selection, ...unit])] : unit;
      }
    } else if (drag?.kind === "draw") {
      const b = drawBox(drag, e.shiftKey);
      if (b.w > 1 && b.h > 1) {
        editor.add([makeShape(defaultSpec(drag.shape), b.x, b.y, b.w, b.h)], true, "Zeichnen");
        editor.tool = "select";
      }
    }
    drag = null;
  }

  /** Box of a shape being drawn; Shift keeps the shape undistorted. */
  function drawBox(d: { shape: ShapeTool; start: Vec2; cur: Vec2 }, keep: boolean) {
    let w = Math.abs(d.cur.x - d.start.x), h = Math.abs(d.cur.y - d.start.y);
    if (keep) {
      const a = naturalAspect(defaultSpec(d.shape));
      if (h > w * a) w = h / a;
      else h = w * a;
    }
    const x = d.cur.x < d.start.x ? d.start.x - w : d.start.x;
    const y = d.cur.y < d.start.y ? d.start.y - h : d.start.y;
    return { x, y, w, h };
  }
  let shiftDown = $state(false);

  /** Right-click on a guide removes it. */
  /** Right-click: removes a guide, otherwise opens the context menu
   *  (an object under the pointer is selected first). */
  function onContextMenu(e: MouseEvent) {
    e.preventDefault();
    const el = document.elementFromPoint(e.clientX, e.clientY);
    const g = el?.closest("[data-guide]")?.getAttribute("data-guide");
    if (g) {
      const [axis, i] = g.split(":");
      editor.guides[axis as "v" | "h"].splice(Number(i), 1);
      guidesChanged();
      return;
    }
    if (nodes.objId || perspective.objId || drag) return;
    const id = el?.closest("[data-obj]")?.getAttribute("data-obj");
    const obj = id ? editor.byId(id) : undefined;
    if (obj && !obj.locked && !editor.selection.includes(obj.id)) editor.selection = editor.expandGroups([obj.id]);
    contextMenu.x = e.clientX;
    contextMenu.y = e.clientY;
    // A handle of the selection counts as the selected objects.
    const onHandle = !!el?.closest("[data-handle]") && editor.selected.length > 0;
    contextMenu.onObject = (!!obj && !obj.locked) || onHandle;
    contextMenu.open = true;
  }

  // ---------- dimensions on the canvas ----------

  let dimEdit = $state<"w" | "h" | null>(null);
  let dimValue = $state("");

  function startDimEdit(key: "w" | "h") {
    const o = single;
    if (!o || o.locked) return;
    dimEdit = key;
    dimValue = fmt(o[key], 2);
  }

  function commitDim() {
    const o = single;
    const key = dimEdit;
    dimEdit = null;
    if (!o || !key) return;
    const v = parseFloat(dimValue.replace(",", "."));
    if (Number.isFinite(v) && v > 0 && Math.abs(v - o[key]) > 1e-6) editor.setSize(o, key, v);
  }

  /** Box (mm) the size labels belong to. */
  const dims = $derived.by(() => {
    if (drag?.kind === "draw") return { ...drawBox(drag, shiftDown), editable: false };
    if (drag?.kind === "line") {
      const len = Math.hypot(drag.cur.x - drag.start.x, drag.cur.y - drag.start.y);
      return { x: Math.min(drag.start.x, drag.cur.x), y: Math.min(drag.start.y, drag.cur.y), w: Math.abs(drag.cur.x - drag.start.x), h: Math.abs(drag.cur.y - drag.start.y), len, editable: false };
    }
    if (!single) return null;
    if (single.rot % 360 === 0) return { x: single.x, y: single.y, w: single.w, h: single.h, editable: !single.locked };
    const b = aabb([single])!;
    return { x: b.x0, y: b.y0, w: b.x1 - b.x0, h: b.y1 - b.y0, sw: single.w, sh: single.h, editable: !single.locked };
  });
  $effect(() => {
    // Selection changed: drop an unfinished edit.
    void single?.id;
    dimEdit = null;
  });

  /** Double-click: path → node editing; in node editing, on the outline →
   *  insert a node, elsewhere → done. */
  function onDblClick(e: MouseEvent) {
    const p = toWorld(e);
    // With pointer capture the event targets the svg itself: hit-test instead.
    const target = document.elementFromPoint(e.clientX, e.clientY) ?? (e.target as Element);
    if (nodes.objId) {
      if (target.closest("[data-node],[data-nh]")) return;
      const o = nodes.obj;
      if (!o) return;
      const hit = nearestSegment(nodes.subs, nodes.fromWorld(p));
      const scale = (o.w / (o.bbox[2] || 1) + o.h / (o.bbox[3] || 1)) / 2;
      if (hit && hit.dist * scale <= px(8)) nodes.insertAt(hit.si, hit.i, hit.t);
      else nodes.stop();
      return;
    }
    if (perspective.objId || brush.mode || editor.picking || editor.tool !== "select") return;
    const id = target.closest("[data-obj]")?.getAttribute("data-obj");
    const o = id ? editor.byId(id) : undefined;
    if (o?.type === "path" && !o.locked) nodes.start(o);
  }

  // Undo/redo or outside changes re-read the edited path; leaving the
  // selection or switching tools ends node editing.
  $effect(() => {
    if (!nodes.objId) return;
    void nodeObj?.d;
    nodes.sync();
  });
  $effect(() => {
    if (nodes.objId && (!editor.selection.includes(nodes.objId) || editor.tool !== "select")) nodes.stop();
  });

  function onWheel(e: WheelEvent) {
    e.preventDefault();
    const r = svg.getBoundingClientRect();
    if (e.shiftKey && !e.ctrlKey) {
      editor.view.panX -= e.deltaY || e.deltaX;
      return;
    }
    const factor = Math.exp(-e.deltaY * (e.ctrlKey ? 0.01 : 0.0018));
    editor.zoomAt(factor, e.clientX - r.left, e.clientY - r.top);
  }

  function onKey(e: KeyboardEvent, down: boolean) {
    shiftDown = e.shiftKey;
    const t = e.target;
    const typing = t instanceof HTMLInputElement || t instanceof HTMLTextAreaElement || t instanceof HTMLSelectElement;
    if (e.code === "Space" && !typing) {
      spaceDown = down;
      if (down) e.preventDefault();
    }
  }

  // ---------- rulers ----------

  function rulerStep(): number {
    for (const s of [1, 2, 5, 10, 20, 50, 100, 200]) if (s * z >= 46) return s;
    return 500;
  }
  const step = $derived(rulerStep());
  function ticks(length: number, pan: number): number[] {
    const from = Math.floor(-pan / z / step) * step;
    const to = (length - pan) / z;
    const out: number[] = [];
    for (let v = from; v <= to; v += step) out.push(v);
    return out;
  }
  const RULER = 22;

  /** Fine grid lines: the snap step when it is visible at this zoom (and divides 50 mm). */
  const minor = $derived(editor.gridSnap && editor.gridStep * z >= 6 && 50 % editor.gridStep === 0 ? editor.gridStep : 10);

  const brushTarget = $derived.by(() => {
    if (!brush.mode || editor.rightTab !== "trace") return null;
    const imgs = editor.selected.filter((o) => o.type === "image");
    return imgs.length === 1 && imgs[0].type === "image" ? imgs[0] : null;
  });

  const cursorStyle = $derived(
    drag?.kind === "pan" ? "grabbing"
      : editor.tool === "pan" || spaceDown ? "grab"
      : editor.picking ? "crosshair"
      : perspective.objId ? "default"
      : brush.mode && brushTarget ? "crosshair"
      : isShapeTool(editor.tool) || editor.tool === "line" || editor.tool === "pen" ? "crosshair"
      : editor.tool === "text" ? "text"
      : "default",
  );

  const perspImg = $derived.by(() => {
    const o = perspective.objId ? editor.byId(perspective.objId) : undefined;
    return o?.type === "image" ? o : null;
  });
  /** Perspective corners in world coordinates. */
  const perspWorld = $derived.by(() => {
    const img = perspImg;
    const a = img ? editor.images[img.imageId] : undefined;
    if (!img || !a) return [];
    return perspective.pts.map((q) => fromLocal(img, { x: (q.x / a.pxW) * img.w, y: (q.y / a.pxH) * img.h }));
  });

  const nodeObj = $derived(nodes.obj);

  const single = $derived(perspective.objId || nodes.objId ? null : editor.selected.length === 1 ? editor.selected[0] : null);
  const multiBox = $derived(editor.selected.length > 1 ? aabb(editor.selected) : null);
  const previewObj = $derived(editor.tracePreview ? editor.byId(editor.tracePreview.objId) : undefined);
  const HANDLES: [number, number][] = [[-1, -1], [0, -1], [1, -1], [1, 0], [1, 1], [0, 1], [-1, 1], [-1, 0]];
</script>

<svelte:window onkeydown={(e) => onKey(e, true)} onkeyup={(e) => onKey(e, false)} />

<div class="wrap" bind:clientWidth={editor.viewport.w} bind:clientHeight={editor.viewport.h}>
  <svg
    bind:this={svg}
    role="application"
    aria-label="Arbeitsfläche"
    style:cursor={cursorStyle}
    onpointerdown={onPointerDown}
    onpointermove={onPointerMove}
    onpointerup={onPointerUp}
    onpointerleave={() => (editor.cursor = null)}
    onwheel={onWheel}
    ondblclick={onDblClick}
    oncontextmenu={onContextMenu}
  >
    <defs>
      <pattern id="grid-minor" width={minor} height={minor} patternUnits="userSpaceOnUse">
        <path d="M{minor} 0H0V{minor}" fill="none" stroke="var(--grid)" stroke-width={px(1)} />
      </pattern>
      <pattern id="grid-major" width="50" height="50" patternUnits="userSpaceOnUse">
        <rect width="50" height="50" fill="url(#grid-minor)" />
        <path d="M50 0H0V50" fill="none" stroke="var(--grid-major)" stroke-width={px(1)} />
      </pattern>
      <pattern id="keepout" width="4" height="4" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
        <rect width="4" height="4" fill="var(--danger)" opacity="0.06" />
        <line x1="0" y1="0" x2="0" y2="4" stroke="var(--danger)" stroke-width="0.6" opacity="0.35" />
      </pattern>
    </defs>

    <g transform="translate({editor.view.panX} {editor.view.panY}) scale({z})">
      <!-- Mat -->
      <!-- Shadow as plain offset rectangles: an SVG blur filter is
           recomputed at every zoom step and slows everything down. -->
      <rect x={px(1)} y={px(3)} width={editor.mat.w} height={editor.mat.h} fill="#000" opacity="0.10" />
      <rect x={-px(1)} y={px(1)} width={editor.mat.w + px(2)} height={editor.mat.h + px(1)} fill="#000" opacity="0.06" />
      <rect x="0" y="0" width={editor.mat.w} height={editor.mat.h} fill={editor.printCut.enabled ? "#ffffff" : "var(--mat)"} />
      {#if editor.showGrid}
        <rect x="0" y="0" width={editor.mat.w} height={editor.mat.h} fill="url(#grid-major)" />
      {/if}
      <rect x="0" y="0" width={editor.mat.w} height={editor.mat.h} fill="none" stroke="var(--mat-border)" stroke-width={px(1)} />

      <!-- Objects -->
      {#each editor.objects as o (o.id)}
        {#if o.visible}
          {#if o.type === "image"}
            {@const a = editor.images[o.imageId]}
            <g data-obj={o.id} transform={boxTransform(o)} opacity={o.opacity}>
              {#if a}
                <image href={a.src} width={o.w} height={o.h} preserveAspectRatio="none" />
              {/if}
              <rect width={o.w} height={o.h} fill="transparent" />
            </g>
          {:else}
            <g data-obj={o.id}>
              <path
                d={o.d}
                transform={pathTransform(o)}
                fill={o.printFill ?? (o.fill ? o.color : "transparent")}
                fill-opacity={o.printFill ? 1 : o.fill ? 0.25 : 1}
                stroke-dasharray={o.cut === false ? "4 3" : undefined}
                fill-rule="evenodd"
                stroke={o.color}
                stroke-width="1.4"
                vector-effect="non-scaling-stroke"
              />
              <rect width={o.w} height={o.h} transform={boxTransform(o)} fill="transparent" pointer-events={o.fill || o.printFill ? "none" : "all"} opacity="0" />
            </g>
          {/if}
        {/if}
      {/each}

      <!-- Print & cut: registration marks and keep-out zones -->
      {#if editor.regmarks}
        {@const r = editor.regmarks}
        <g pointer-events="none">
          <path
            fill-rule="evenodd"
            fill="url(#keepout)"
            d="M0 0H{editor.mat.w}V{editor.mat.h}H0Z M{r.originX} {r.originY}H{r.originX + r.width}V{r.originY + r.length}H{r.originX}Z"
          />
          {#each editor.regZones() as [x, y, w, h]}
            <rect {x} {y} width={w} height={h} fill="url(#keepout)" />
          {/each}
          <rect x={r.originX} y={r.originY} width="5" height="5" fill="#000" />
          <path d={regBracketPath(r)} fill="none" stroke="#000" stroke-width="0.5" stroke-linejoin="miter" />
        </g>
      {/if}

      <!-- Guides -->
      {#each ["v", "h"] as const as axis}
        {#each editor.guides[axis] as g, i}
          {@const x0 = -editor.view.panX / z}
          {@const y0 = -editor.view.panY / z}
          {@const x1 = (editor.viewport.w - editor.view.panX) / z}
          {@const y1 = (editor.viewport.h - editor.view.panY) / z}
          {@const active = drag?.kind === "guide" && drag.axis === axis && drag.i === i}
          {#if axis === "v"}
            <line x1={g} y1={y0} x2={g} y2={y1} class="guide" class:active stroke-width={px(1)} pointer-events="none" />
            <line data-guide="v:{i}" x1={g} y1={y0} x2={g} y2={y1} stroke="transparent" stroke-width={px(7)} style:cursor="col-resize" />
          {:else}
            <line x1={x0} y1={g} x2={x1} y2={g} class="guide" class:active stroke-width={px(1)} pointer-events="none" />
            <line data-guide="h:{i}" x1={x0} y1={g} x2={x1} y2={g} stroke="transparent" stroke-width={px(7)} style:cursor="row-resize" />
          {/if}
        {/each}
      {/each}

      <!-- Live trace preview -->
      {#if editor.tracePreview && previewObj?.type === "image" && !perspective.objId}
        {@const r = editor.tracePreview.result}
        <g transform="{boxTransform(previewObj)} scale({previewObj.w / r.width} {previewObj.h / r.height})" pointer-events="none">
          {#each r.layers as l}
            <path d={l.d} fill={l.color} fill-opacity="0.35" fill-rule="evenodd" stroke="var(--accent)" stroke-width="1.5" vector-effect="non-scaling-stroke" />
          {/each}
        </g>
      {/if}

      <!-- Brush stroke in progress and brush cursor -->
      {#if brushTarget && brush.stroke.length}
        {@const a = editor.images[brushTarget.imageId]}
        {#if a}
          <g transform="{boxTransform(brushTarget)} scale({brushTarget.w / a.pxW} {brushTarget.h / a.pxH})" pointer-events="none">
            <polyline
              points={brush.stroke.map((q) => `${q.x},${q.y}`).join(" ")}
              fill="none"
              stroke={brush.mode === "erase" ? "#ffffff" : brush.color}
              stroke-opacity={brush.mode === "erase" ? 0.85 : 1}
              stroke-width={brush.sizePx(brushTarget)}
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </g>
        {/if}
      {/if}
      {#if brushTarget && editor.cursor}
        <circle cx={editor.cursor.x} cy={editor.cursor.y} r={brush.size / 2} fill="none" stroke="var(--accent)" stroke-width={px(1.2)} pointer-events="none" />
      {/if}

      <!-- Node editing -->
      {#if nodeObj}
        <path d={nodeObj.d} transform={pathTransform(nodeObj)} fill="none" stroke="var(--accent)" stroke-width="1.6" vector-effect="non-scaling-stroke" pointer-events="none" />
        <g>
          {#each nodes.subs as s, si}
            {#each s.nodes as n, ni}
              {@const k = key(si, ni)}
              {@const on = nodes.sel.includes(k)}
              {@const w = nodes.toWorld(n)}
              {#if on}
                {#each ["cin", "cout"] as const as side}
                  {@const c = n[side]}
                  {#if c}
                    {@const cw = nodes.toWorld(c)}
                    <line x1={w.x} y1={w.y} x2={cw.x} y2={cw.y} stroke="var(--accent)" stroke-width={px(1)} pointer-events="none" />
                    <circle data-nh="{si}:{ni}:{side}" cx={cw.x} cy={cw.y} r={px(4)} fill="var(--panel)" stroke="var(--accent)" stroke-width={px(1.5)} style:cursor="move" />
                  {/if}
                {/each}
              {/if}
              {#if n.smooth}
                <circle data-node={k} cx={w.x} cy={w.y} r={px(4)} fill={on ? "var(--accent)" : "var(--panel)"} stroke="var(--accent)" stroke-width={px(1.5)} style:cursor="move" />
              {:else}
                <rect data-node={k} x={w.x - px(3.5)} y={w.y - px(3.5)} width={px(7)} height={px(7)} fill={on ? "var(--accent)" : "var(--panel)"} stroke="var(--accent)" stroke-width={px(1.5)} style:cursor="move" />
              {/if}
            {/each}
          {/each}
        </g>
      {/if}
      {#if drag?.kind === "nodeMarquee"}
        {@const x = Math.min(drag.start.x, drag.cur.x)}
        {@const y = Math.min(drag.start.y, drag.cur.y)}
        <rect {x} {y} width={Math.abs(drag.cur.x - drag.start.x)} height={Math.abs(drag.cur.y - drag.start.y)} fill="var(--accent-soft)" stroke="var(--accent)" stroke-width={px(1)} pointer-events="none" />
      {/if}

      <!-- Perspective correction -->
      {#if perspWorld.length === 4}
        {@const pts = perspWorld.map((q) => `${q.x},${q.y}`).join(" ")}
        <g>
          <polygon points={pts} fill="var(--accent)" fill-opacity="0.08" stroke="var(--accent)" stroke-width={px(1.5)} pointer-events="none" />
          {#each [0, 1] as k}
            <!-- Guide lines through the middle help to line up the edges -->
            {@const [a, b, c, d] = k === 0 ? [0, 1, 3, 2] : [0, 3, 1, 2]}
            <line
              x1={(perspWorld[a].x + perspWorld[c].x) / 2}
              y1={(perspWorld[a].y + perspWorld[c].y) / 2}
              x2={(perspWorld[b].x + perspWorld[d].x) / 2}
              y2={(perspWorld[b].y + perspWorld[d].y) / 2}
              stroke="var(--accent)"
              stroke-width={px(1)}
              stroke-dasharray="{px(4)} {px(4)}"
              pointer-events="none"
            />
          {/each}
          {#each perspWorld as q, i}
            <circle data-persp={i} cx={q.x} cy={q.y} r={px(8)} fill={perspective.custom && i === 0 ? "var(--accent)" : "var(--panel)"} fill-opacity="0.6" stroke="var(--accent)" stroke-width={px(2)} style:cursor="move" />
            <circle cx={q.x} cy={q.y} r={px(1.5)} fill="var(--accent)" pointer-events="none" />
          {/each}
        </g>
      {/if}

      <!-- Selection -->
      {#each editor.selected as o (o.id)}
        {#if editor.selected.length > 1}
          <polygon points={corners(o).map((c) => `${c.x},${c.y}`).join(" ")} fill="none" stroke="var(--accent)" stroke-width={px(1)} stroke-dasharray="{px(4)} {px(3)}" pointer-events="none" />
        {/if}
      {/each}
      {#if multiBox}
        <!-- While rotating, the frame turns with the objects instead of growing. -->
        {@const b = drag?.kind === "grotate" ? drag.box0 : multiBox}
        {@const bw = b.x1 - b.x0}
        {@const bh = b.y1 - b.y0}
        {@const anyMovable = editor.selected.some((o) => !o.locked)}
        <g transform="translate({b.x0} {b.y0}) rotate({drag?.kind === 'grotate' ? drag.delta : 0} {bw / 2} {bh / 2})">
          <rect width={bw} height={bh} fill="none" stroke="var(--accent)" stroke-width={px(1.2)} pointer-events="none" />
          {#if anyMovable}
            <line x1={bw / 2} y1="0" x2={bw / 2} y2={-px(26)} stroke="var(--accent)" stroke-width={px(1.2)} />
            <circle data-handle="rot" cx={bw / 2} cy={-px(26)} r={px(5.5)} fill="var(--panel)" stroke="var(--accent)" stroke-width={px(1.5)} style:cursor="grab" />
            {#each HANDLES as [hx, hy]}
              <rect
                data-handle="{hx},{hy}"
                x={((hx + 1) / 2) * bw - px(4.5)}
                y={((hy + 1) / 2) * bh - px(4.5)}
                width={px(9)}
                height={px(9)}
                rx={px(2)}
                fill="var(--panel)"
                stroke="var(--accent)"
                stroke-width={px(1.5)}
                style:cursor={hx === 0 ? "ns-resize" : hy === 0 ? "ew-resize" : hx === hy ? "nwse-resize" : "nesw-resize"}
              />
            {/each}
          {/if}
        </g>
      {/if}
      {#if single}
        <g transform="translate({single.x} {single.y}) rotate({single.rot} {single.w / 2} {single.h / 2})">
          <rect width={single.w} height={single.h} fill="none" stroke={single.locked ? "var(--text-3)" : "var(--accent)"} stroke-width={px(1.2)} pointer-events="none" />
          {#if !single.locked}
            <line x1={single.w / 2} y1="0" x2={single.w / 2} y2={-px(26)} stroke="var(--accent)" stroke-width={px(1.2)} />
            <circle data-handle="rot" cx={single.w / 2} cy={-px(26)} r={px(5.5)} fill="var(--panel)" stroke="var(--accent)" stroke-width={px(1.5)} style:cursor="grab" />
            {#each HANDLES as [hx, hy]}
              <rect
                data-handle="{hx},{hy}"
                x={((hx + 1) / 2) * single.w - px(4.5)}
                y={((hy + 1) / 2) * single.h - px(4.5)}
                width={px(9)}
                height={px(9)}
                rx={px(2)}
                fill="var(--panel)"
                stroke="var(--accent)"
                stroke-width={px(1.5)}
                style:cursor={hx === 0 ? "ns-resize" : hy === 0 ? "ew-resize" : hx === hy ? "nwse-resize" : "nesw-resize"}
              />
            {/each}
          {/if}
        </g>
      {/if}

      <!-- Marquee / drawing preview -->
      {#if drag?.kind === "marquee"}
        {@const x = Math.min(drag.start.x, drag.cur.x)}
        {@const y = Math.min(drag.start.y, drag.cur.y)}
        <rect {x} {y} width={Math.abs(drag.cur.x - drag.start.x)} height={Math.abs(drag.cur.y - drag.start.y)} fill="var(--accent-soft)" stroke="var(--accent)" stroke-width={px(1)} pointer-events="none" />
      {:else if drag?.kind === "draw"}
        {@const b = drawBox(drag, shiftDown)}
        {#if b.w > 0.01 && b.h > 0.01}
          <path d={shapePath(defaultSpec(drag.shape), b.w, b.h)} transform="translate({b.x} {b.y})" fill="none" stroke="var(--cut)" stroke-width={px(1.4)} pointer-events="none" />
        {/if}
      {:else if drag?.kind === "line"}
        <line x1={drag.start.x} y1={drag.start.y} x2={drag.cur.x} y2={drag.cur.y} stroke="var(--cut)" stroke-width={px(1.4)} pointer-events="none" />
      {:else if drag?.kind === "pen"}
        <polyline points={drag.pts.map((q) => `${q.x},${q.y}`).join(" ")} fill="none" stroke="var(--cut)" stroke-width={px(1.4)} stroke-linejoin="round" stroke-linecap="round" pointer-events="none" />
      {/if}

      <!-- Snap indicators -->
      {#if snapLine.x !== null}
        <line x1={snapLine.x} y1={-editor.view.panY / z} x2={snapLine.x} y2={(editor.viewport.h - editor.view.panY) / z} class="snap" stroke-width={px(1)} pointer-events="none" />
      {/if}
      {#if snapLine.y !== null}
        <line x1={-editor.view.panX / z} y1={snapLine.y} x2={(editor.viewport.w - editor.view.panX) / z} y2={snapLine.y} class="snap" stroke-width={px(1)} pointer-events="none" />
      {/if}
    </g>

    <!-- Rulers (screen space) -->
    <g class="ruler" pointer-events="none">
      <rect x="0" y="0" width={editor.viewport.w} height={RULER} fill="var(--ruler)" />
      <rect x="0" y="0" width={RULER} height={editor.viewport.h} fill="var(--ruler)" />
      {#each ticks(editor.viewport.w, editor.view.panX) as v}
        {@const sx = editor.view.panX + v * z}
        {#if sx > RULER}
          <line x1={sx} y1={RULER - 8} x2={sx} y2={RULER} stroke="var(--border-strong)" />
          <text x={sx + 3} y="11">{v}</text>
          <line x1={sx + (step * z) / 2} y1={RULER - 4} x2={sx + (step * z) / 2} y2={RULER} stroke="var(--border)" />
        {/if}
      {/each}
      {#each ticks(editor.viewport.h, editor.view.panY) as v}
        {@const sy = editor.view.panY + v * z}
        {#if sy > RULER}
          <line x1={RULER - 8} y1={sy} x2={RULER} y2={sy} stroke="var(--border-strong)" />
          <text x="11" y={sy + 3} transform="rotate(-90 11 {sy + 3})">{v}</text>
          <line x1={RULER - 4} y1={sy + (step * z) / 2} x2={RULER} y2={sy + (step * z) / 2} stroke="var(--border)" />
        {/if}
      {/each}
      {#if editor.cursor}
        <line x1={editor.view.panX + editor.cursor.x * z} y1="0" x2={editor.view.panX + editor.cursor.x * z} y2={RULER} stroke="var(--accent)" />
        <line x1="0" y1={editor.view.panY + editor.cursor.y * z} x2={RULER} y2={editor.view.panY + editor.cursor.y * z} stroke="var(--accent)" />
      {/if}
      <line x1="0" y1={RULER} x2={editor.viewport.w} y2={RULER} stroke="var(--border)" />
      <line x1={RULER} y1="0" x2={RULER} y2={editor.viewport.h} stroke="var(--border)" />
      <rect x="0" y="0" width={RULER} height={RULER} fill="var(--ruler)" />
      <text x="4" y="14" class="unit">mm</text>
    </g>
    <!-- Drag a guide out of a ruler -->
    <rect data-ruler="h" x={RULER} y="0" width={Math.max(0, editor.viewport.w - RULER)} height={RULER} fill="transparent" style:cursor="row-resize">
      <title>{t("Ziehen für eine Hilfslinie")}</title>
    </rect>
    <rect data-ruler="v" x="0" y={RULER} width={RULER} height={Math.max(0, editor.viewport.h - RULER)} fill="transparent" style:cursor="col-resize">
      <title>{t("Ziehen für eine Hilfslinie")}</title>
    </rect>
  </svg>

  {#if dims && !perspective.objId && !nodes.objId}
    {@const sx = editor.view.panX + dims.x * z}
    {@const sy = editor.view.panY + dims.y * z}
    {#if "len" in dims && dims.len !== undefined}
      <div class="dim" style:left="{sx + (dims.w * z) / 2}px" style:top="{sy + dims.h * z + 10}px">{fmt(dims.len, 1)} mm</div>
    {:else}
      {@const wv = "sw" in dims && dims.sw !== undefined ? dims.sw : dims.w}
      {@const hv = "sh" in dims && dims.sh !== undefined ? dims.sh : dims.h}
      <div class="dim" class:edit={dims.editable} style:left="{sx + (dims.w * z) / 2}px" style:top="{sy + dims.h * z + 10}px">
        {#if dimEdit === "w"}
          <!-- svelte-ignore a11y_autofocus -->
          <input bind:value={dimValue} autofocus onkeydown={(e) => { if (e.key === "Enter") commitDim(); else if (e.key === "Escape") dimEdit = null; e.stopPropagation(); }} onblur={commitDim} />
        {:else if dims.editable}
          <button title={t("Breite eingeben")} onclick={() => startDimEdit("w")}>{fmt(wv, 1)} mm</button>
        {:else}
          {fmt(wv, 1)} mm
        {/if}
      </div>
      <div class="dim vert" class:edit={dims.editable} style:left="{sx + dims.w * z + 10}px" style:top="{sy + (dims.h * z) / 2}px">
        {#if dimEdit === "h"}
          <!-- svelte-ignore a11y_autofocus -->
          <input bind:value={dimValue} autofocus onkeydown={(e) => { if (e.key === "Enter") commitDim(); else if (e.key === "Escape") dimEdit = null; e.stopPropagation(); }} onblur={commitDim} />
        {:else if dims.editable}
          <button title={t("Höhe eingeben")} onclick={() => startDimEdit("h")}>{fmt(hv, 1)} mm</button>
        {:else}
          {fmt(hv, 1)} mm
        {/if}
      </div>
    {/if}
  {/if}

  {#if editor.picking}
    <div class="hint">{t("Klicke auf eine Farbe im Bild")} · <kbd>Esc</kbd> {t("zum Abbrechen")}</div>
  {:else if nodes.objId}
    <div class="hint">{t("Knoten ziehen · Doppelklick auf die Linie = neuer Knoten")} · <kbd>{t("Entf")}</kbd> {t("löscht")} · <kbd>Esc</kbd> {t("fertig")}</div>
  {:else if perspective.objId}
    {#if perspective.custom}
      <div class="hint">{t("Punkte auf die Ecken des schwarzen Rahmens ziehen · gefüllter Punkt an die Ecke beim großen Quadrat")}</div>
    {:else}
      <div class="hint">{t("Die vier Punkte auf die Ecken des Blatts ziehen · rechts „Entzerren“")}</div>
    {/if}
  {/if}
</div>

<style>
  .wrap {
    position: relative;
    flex: 1;
    min-width: 0;
    overflow: hidden;
    background: var(--canvas);
  }
  svg {
    display: block;
    width: 100%;
    height: 100%;
    touch-action: none;
  }
  .ruler text {
    font-size: 9.5px;
    fill: var(--ruler-text);
    font-variant-numeric: tabular-nums;
  }
  .ruler .unit {
    font-size: 8.5px;
  }
  .hint {
    position: absolute;
    top: 34px;
    left: 50%;
    transform: translateX(-50%);
    padding: 6px 12px;
    border-radius: 999px;
    background: var(--panel);
    box-shadow: var(--shadow);
    color: var(--text-2);
  }
  kbd {
    font: inherit;
    font-size: 11px;
    padding: 0 4px;
    border: 1px solid var(--border);
    border-radius: 4px;
  }
  .guide {
    stroke: #0ea5e9;
    opacity: 0.85;
  }
  .guide.active {
    stroke-dasharray: none;
    opacity: 1;
  }
  .snap {
    stroke: #f43f5e;
    stroke-dasharray: 4 3;
    vector-effect: non-scaling-stroke;
  }
  .dim {
    position: absolute;
    transform: translateX(-50%);
    padding: 1px 6px;
    border-radius: 6px;
    background: var(--panel);
    box-shadow: var(--shadow);
    color: var(--text-2);
    font-size: 11px;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
    pointer-events: none;
  }
  .dim.vert {
    transform: translateY(-50%);
  }
  .dim.edit {
    pointer-events: auto;
    padding: 0;
  }
  .dim button {
    border: 0;
    background: none;
    padding: 1px 6px;
    font: inherit;
    color: inherit;
    cursor: text;
  }
  .dim button:hover {
    color: var(--accent);
  }
  .dim input {
    width: 64px;
    height: 20px;
    padding: 0 6px;
    border: 1px solid var(--accent);
    border-radius: 6px;
    background: var(--panel);
    font: inherit;
    text-align: right;
    outline: none;
  }
</style>
