<template>
	<main class="main">
		<header class="page-head">
			<div class="titles">
				<h1>Queue</h1>
				<span class="muted">Drop a month of photos, videos and links. They go out in this order from the start date, as many a day as you choose. Adding them is the approval.</span>
			</div>
			<label class="field" style="flex-direction: row; align-items: center; gap: 8px">Group
				<select id="q-group" v-model="groupName" @change="load" style="width: auto">
					<option v-for="g in groupNames" :key="g" :value="g">{{ g }}</option>
				</select>
			</label>
		</header>

		<div v-if="loading" class="row"><div class="spinner"></div><span class="muted">Loading…</span></div>
		<template v-else-if="q">
			<p class="small where" :class="{ warn: !reachable }">
				<template v-if="q.group.posting_method === 'Post Directly' && q.group.target">Posts straight into <b>{{ q.group.target }}</b> every day at {{ q.group.post_time }}.</template>
				<template v-else-if="q.group.posting_method === 'Post Directly'">No WhatsApp group is chosen yet. Choose it on <router-link to="/groups">Groups</router-link>, or posts go to the admin to forward.</template>
				<template v-else>Sent to {{ q.group.admin_name || "the group admin" }} every day at {{ q.group.post_time }} to forward into the group.</template>
				<template v-if="q.group.weekly"> Adding posts here stops this group's weekly plan.</template>
			</p>

			<section class="card card-pad add" aria-label="Add posts">
				<label class="drop" :class="{ over: dragOver }" for="q-files"
					@dragover.prevent="dragOver = true" @dragleave="dragOver = false" @drop.prevent="onDrop">
					<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M12 16V4M6 10l6-6 6 6M4 20h16" /></svg>
					<b>Drop photos and videos here, or click to choose</b>
					<span class="xs muted">JPG, PNG or WEBP up to 5 MB · MP4 up to 16 MB · sorted by file name (day01, day02…)</span>
					<input id="q-files" type="file" multiple accept="image/jpeg,image/png,image/webp,video/mp4" class="sr" @change="onPick">
				</label>
				<div class="row" style="align-items: flex-end">
					<label class="field grow">Or paste YouTube / Instagram links, one per line
						<textarea id="q-links" v-model="linkText" rows="2" placeholder="https://youtube.com/shorts/…"></textarea>
					</label>
					<button class="btn" :disabled="!linkText.trim()" @click="addLinks">Add links</button>
				</div>

				<template v-if="drafts.length">
					<div class="row">
						<label class="field" style="flex-direction: row; align-items: center; gap: 8px">Start on
							<input id="q-start" type="date" v-model="startDate" :min="todayStr" class="inp">
						</label>
						<label class="field" style="flex-direction: row; align-items: center; gap: 8px">Posts a day
							<input id="q-per-day" type="number" v-model.number="perDay" min="1" :max="q.max_per_day" class="inp" style="width: 70px">
						</label>
						<label class="field" style="flex-direction: row; align-items: center; gap: 8px">{{ perDayN > 1 ? "First post at" : "Time" }}
							<input id="q-time" type="time" v-model="postTime" class="inp">
						</label>
						<label v-if="perDayN > 1" class="field" style="flex-direction: row; align-items: center; gap: 8px">Then every
							<select id="q-gap" v-model.number="gap" class="inp" style="width: auto">
								<option v-for="g in GAPS" :key="g.m" :value="g.m">{{ g.t }}</option>
							</select>
						</label>
						<span class="small muted grow">{{ drafts.length }} post{{ drafts.length === 1 ? "" : "s" }} · {{ fmtDate(draftDates[0]) }} to {{ fmtDate(draftDates[draftDates.length - 1]) }}</span>
						<button class="btn" :disabled="saving" @click="drafts = []">Clear</button>
					</div>
					<p v-if="pastMidnight" class="small where warn">The last post of the day would be after midnight. Start earlier, post fewer a day or pick a shorter gap.</p>
					<p v-if="startsNow" class="small where warn">{{ postTime }} has already passed today, so today's posts with a time already gone go out within about 10 minutes of adding them.</p>
					<p v-if="alreadyOnStart" class="small muted">{{ alreadyOnStart }} post{{ alreadyOnStart === 1 ? " is" : "s are" }} already queued for {{ fmtDate(startDate) }}; these are added alongside.</p>
					<ol class="rows">
						<li v-for="(d, i) in drafts" :key="d.key" class="r" :class="{ bad: d.error }">
							<span class="date"><b>{{ fmtDate(draftDates[i], { weekday: "short" }) }}</b><span>{{ fmtDate(draftDates[i], { day: "numeric", month: "short" }) }}</span><span class="xs muted">{{ draftTimes[i] }}</span></span>
							<span class="thumb">
								<img v-if="d.kind === 'Photo'" :src="d.preview" alt="">
								<video v-else-if="d.kind === 'Video' && d.preview" :src="d.preview" muted preload="metadata"></video>
								<img v-else-if="ytThumb(d.link)" :src="ytThumb(d.link)" alt="">
								<span v-else class="xs">Link</span>
							</span>
							<span class="body">
								<span class="small name" :title="d.name">{{ d.name }}</span>
								<input :id="`q-cap-${d.key}`" type="text" v-model="d.caption" placeholder="Caption (optional)" :aria-label="`Caption for ${d.name}`">
								<span v-if="d.error" class="xs" style="color: var(--red)">{{ d.error }}</span>
							</span>
							<span class="acts">
								<button class="btn sm" :disabled="i === 0 || saving" :aria-label="`Move ${d.name} up`" @click="move(i, -1)">↑</button>
								<button class="btn sm" :disabled="i === drafts.length - 1 || saving" :aria-label="`Move ${d.name} down`" @click="move(i, 1)">↓</button>
								<button class="btn sm" :disabled="saving" :aria-label="`Remove ${d.name}`" @click="drafts.splice(i, 1)">✕</button>
							</span>
						</li>
					</ol>
					<div class="row" style="justify-content: flex-end">
						<span v-if="saving" class="small muted">{{ progress }}</span>
						<button class="btn primary" :disabled="saving || tooBig || pastMidnight" @click="save">
							{{ saving ? "Adding…" : `Add ${drafts.length} post${drafts.length === 1 ? "" : "s"} to the queue` }}</button>
					</div>
				</template>
			</section>

			<section class="card" style="overflow: hidden">
				<div class="section-head">
					<h2>Coming up</h2>
					<span class="small muted">{{ upcoming.length ? `${upcoming.length} queued, until ${fmtDate(upcoming[upcoming.length - 1].post_date)}` : "Nothing queued" }}</span>
				</div>
				<div v-if="!upcoming.length" class="empty" style="margin: 16px">Add posts above and they appear here by date.</div>
				<ol v-else class="rows list">
					<li v-for="p in upcoming" :key="p.name" class="r">
						<span class="date"><b>{{ fmtDate(p.post_date, { weekday: "short" }) }}</b><span>{{ fmtDate(p.post_date, { day: "numeric", month: "short" }) }}</span><span class="xs muted">{{ p.post_time }}</span></span>
						<span class="thumb"><PostThumb :c="p.content_doc" /></span>
						<span class="body">
							<span class="small name">{{ p.content_doc?.title || p.content_type }}</span>
							<input :id="`q-pc-${p.name}`" type="text" :value="p.caption" placeholder="Caption (optional)" :aria-label="`Caption for ${p.post_date}`"
								:disabled="p.status !== 'Approved' && p.status !== 'Proposed'" @change="setCaption(p, $event.target.value)">
							<span v-if="p.error" class="xs" style="color: var(--amber)">{{ p.error }}</span>
						</span>
						<span class="acts">
							<span class="chip" :class="chip(p).c">{{ chip(p).t }}</span>
							<button v-if="isManager && p.status === 'Approved'" class="btn sm" :disabled="busy === p.name" @click="sendNow(p)">Send now</button>
							<button v-if="['Approved', 'Proposed'].includes(p.status)" class="btn sm" :disabled="busy === p.name" @click="remove(p)">Remove</button>
						</span>
					</li>
				</ol>
			</section>

			<section v-if="recent.length" class="card" style="overflow: hidden">
				<div class="section-head"><h2>Last 7 days</h2></div>
				<ol class="rows list">
					<li v-for="p in recent" :key="p.name" class="r past">
						<span class="date"><b>{{ fmtDate(p.post_date, { weekday: "short" }) }}</b><span>{{ fmtDate(p.post_date, { day: "numeric", month: "short" }) }}</span></span>
						<span class="thumb"><PostThumb :c="p.content_doc" /></span>
						<span class="body"><span class="small name">{{ p.content_doc?.title || p.content_type }}</span>
							<span v-if="p.error" class="xs muted">{{ p.error }}</span></span>
						<span class="acts"><span class="chip" :class="chip(p).c">{{ chip(p).t }}</span></span>
					</li>
				</ol>
			</section>
		</template>
	</main>
</template>

<script setup>
import { computed, h, onMounted, ref } from "vue";
import { call, fmtDate, refreshCounts, store, toast, upload } from "../api.js";

const MAX = { Photo: 5 * 1048576, Video: 16 * 1048576 };
const isManager = computed(() => store.boot?.is_manager);
const groupNames = ref([]);
const groupName = ref("");
const q = ref(null);
const loading = ref(true);
const drafts = ref([]);
const linkText = ref("");
const startDate = ref("");
const perDay = ref(1);
const GAPS = [{ m: 0, t: "all at once" }, { m: 15, t: "15 minutes" }, { m: 30, t: "30 minutes" }, { m: 60, t: "1 hour" },
	{ m: 120, t: "2 hours" }, { m: 180, t: "3 hours" }, { m: 240, t: "4 hours" }];
const gap = ref(60);
const postTime = ref("");
const dragOver = ref(false);
const saving = ref(false);
const progress = ref("");
const busy = ref("");
let seq = 0;

const iso = (d) => d.toISOString().slice(0, 10);
const todayStr = iso(new Date(Date.now() - new Date().getTimezoneOffset() * 60000));
const reachable = computed(() => q.value?.group.posting_method !== "Post Directly" || q.value?.group.target);
const upcoming = computed(() => (q.value?.posts || []).filter((p) => p.post_date >= todayStr && !["Posted", "Missed", "Failed"].includes(p.status)));
const recent = computed(() => (q.value?.posts || []).filter((p) => !upcoming.value.includes(p)).reverse());
const tooBig = computed(() => drafts.value.some((d) => d.error && !d.url));

// `perDay` posts a day from the start date; the server works out the same dates
const perDayN = computed(() => Math.min(Math.max(Math.floor(perDay.value) || 1, 1), q.value?.max_per_day || 10));
const draftDates = computed(() => {
	const start = new Date(`${startDate.value || q.value?.next_start || todayStr}T00:00:00Z`);
	return drafts.value.map((_, i) => {
		const day = new Date(start);
		day.setUTCDate(day.getUTCDate() + Math.floor(i / perDayN.value));
		return iso(day);
	});
});
// first post at the chosen time, the rest of the day `gap` minutes apart (same as the server)
const gapN = computed(() => (perDayN.value > 1 ? gap.value : 0));
const startMin = computed(() => { const [h, m] = (postTime.value || "08:00").split(":").map(Number); return h * 60 + m; });
const draftTimes = computed(() => drafts.value.map((_, i) => {
	const t = startMin.value + gapN.value * (i % perDayN.value);
	return `${String(Math.floor(t / 60)).padStart(2, "0")}:${String(t % 60).padStart(2, "0")}`;
}));
const pastMidnight = computed(() => drafts.value.length > 0
	&& startMin.value + gapN.value * (Math.min(perDayN.value, drafts.value.length) - 1) >= 24 * 60);
const startsNow = computed(() => drafts.value.length && startDate.value === todayStr && postTime.value
	&& postTime.value <= new Date().toTimeString().slice(0, 5));
const alreadyOnStart = computed(() => (q.value?.posts || []).filter((p) => p.post_date === startDate.value
	&& ["Approved", "Sent to Admin", "Posted"].includes(p.status)).length);

async function load() {
	loading.value = true;
	try {
		q.value = await call("queue", { group: groupName.value });
		startDate.value = q.value.next_start;
		postTime.value = q.value.group.post_time;
		try { localStorage.setItem("tc-queue-group", groupName.value); } catch (e) { /* optional */ }
	} catch (e) {
		toast(e.message, "err");
	}
	loading.value = false;
}

function addFiles(list) {
	const files = [...list].sort((a, b) => a.name.localeCompare(b.name, undefined, { numeric: true }));
	for (const f of files) {
		const kind = f.type.startsWith("image/") ? "Photo" : f.type.startsWith("video/") ? "Video" : null;
		if (!kind) { toast(`${f.name}: only photos and MP4 videos`, "err"); continue; }
		const error = f.size > MAX[kind] ? `${(f.size / 1048576).toFixed(1)} MB is over the ${MAX[kind] / 1048576} MB WhatsApp limit. Compress it or remove it.` : "";
		drafts.value.push({ key: ++seq, kind, file: f, name: f.name, preview: URL.createObjectURL(f), caption: "", error, url: null });
	}
}
const onPick = (e) => { addFiles(e.target.files); e.target.value = ""; };
const onDrop = (e) => { dragOver.value = false; addFiles(e.dataTransfer.files); };
function addLinks() {
	for (const line of linkText.value.split(/\s*\n\s*/)) {
		const link = line.trim();
		if (!link) continue;
		drafts.value.push({ key: ++seq, kind: "Link", link, name: link, caption: "", error: "" });
	}
	linkText.value = "";
}
function move(i, step) {
	const list = drafts.value;
	[list[i], list[i + step]] = [list[i + step], list[i]];
}

async function save() {
	saving.value = true;
	try {
		const files = drafts.value.filter((d) => d.file && !d.url);
		for (const [n, d] of files.entries()) {
			progress.value = `Uploading ${n + 1} of ${files.length}…`;
			d.url = await upload(d.file);
		}
		progress.value = "Adding to the queue…";
		drafts.value.forEach((d) => (d.error = ""));
		const items = drafts.value.map((d) => ({ file: d.url || null, link: d.link || null, caption: d.caption, title: d.name }));
		const r = await call("queue_add", { group: groupName.value, items, start_date: startDate.value, post_time: postTime.value,
			per_day: perDayN.value, gap_minutes: gapN.value }, { post: true });
		if (r.errors) {
			r.errors.forEach((e) => (drafts.value[e.row].error = e.error));
			toast(`Nothing was added: fix or remove the ${r.errors.length} marked row${r.errors.length === 1 ? "" : "s"}`, "err");
		} else {
			toast(`${r.created} posts queued, ${fmtDate(r.first)} to ${fmtDate(r.last)}` + (r.due_now ? ". Today's go out within a few minutes" : ""));
			drafts.value = [];
			refreshCounts();
			await load();
		}
	} catch (e) {
		toast(e.message, "err");
	}
	progress.value = "";
	saving.value = false;
}

async function setCaption(p, caption) {
	try {
		Object.assign(p, await call("set_caption", { post_name: p.name, caption }, { post: true }));
		toast("Caption saved");
	} catch (e) {
		toast(e.message, "err");
	}
}
async function remove(p) {
	busy.value = p.name;
	try {
		await call("decide", { post_name: p.name, action: "skip" }, { post: true });
		toast(`Removed the ${fmtDate(p.post_date)} post`);
		await load();
	} catch (e) {
		toast(e.message, "err");
	}
	busy.value = "";
}
async function sendNow(p) {
	busy.value = p.name;
	try {
		const r = await call("send_now", { post_name: p.name }, { post: true });
		toast(r.method === "direct" ? `Posting into ${r.target}… refresh in a minute` : `Sent to ${r.target || "the admin"}`);
		setTimeout(load, 30000);
	} catch (e) {
		toast(e.message, "err");
	}
	busy.value = "";
}

function chip(p) {
	if (p.status === "Approved") return { t: "Queued", c: "green" };
	if (p.status === "Posted") return { t: "Posted", c: "green" };
	if (p.status === "Sent to Admin") return { t: "With admin", c: "amber" };
	if (p.status === "Proposed") return { t: "Needs approval", c: "amber" };
	return { t: p.status, c: ["Failed", "Missed"].includes(p.status) ? "red" : "grey" };
}
function ytThumb(link) {
	const m = (link || "").match(/(?:youtu\.be\/|v=|shorts\/)([\w-]{6,})/);
	return m ? `https://i.ytimg.com/vi/${m[1]}/default.jpg` : "";
}
const PostThumb = (props) => {
	const c = props.c;
	if (!c) return h("span", { class: "xs" }, "—");
	if (c.file && c.content_type === "Photo") return h("img", { src: c.file, alt: "", loading: "lazy" });
	if (c.file) return h("video", { src: c.file, muted: true, preload: "metadata" });
	const t = ytThumb(c.link);
	return t ? h("img", { src: t, alt: "", loading: "lazy" }) : h("span", { class: "xs" }, "Link");
};
PostThumb.props = ["c"];

onMounted(async () => {
	try {
		const g = await call("groups");
		groupNames.value = [...g.groups].sort((a, b) => b.enabled - a.enabled).map((x) => x.name);
		let saved = "";
		try { saved = localStorage.getItem("tc-queue-group") || ""; } catch (e) { /* optional */ }
		groupName.value = groupNames.value.includes(saved) ? saved : groupNames.value[0] || "";
	} catch (e) {
		toast(e.message, "err");
	}
	if (groupName.value) await load();
	else loading.value = false;
});
</script>

<style scoped>
.where { padding: 10px 14px; border-radius: 10px; background: var(--green-soft); color: var(--green-dark); }
.where.warn { background: var(--amber-soft); color: var(--amber); }
.add { display: flex; flex-direction: column; gap: 14px; }
.drop { display: flex; flex-direction: column; align-items: center; gap: 6px; padding: 26px 16px; border: 2px dashed #cfd6d2;
	border-radius: 12px; cursor: pointer; text-align: center; color: var(--ink); background: var(--panel); }
.drop.over, .drop:hover { border-color: var(--green); background: var(--green-soft); }
.drop:focus-within { outline: 2px solid var(--green); outline-offset: 2px; }
.sr { position: absolute; width: 1px; height: 1px; opacity: 0; pointer-events: none; }
.inp { font: 400 14px "IBM Plex Sans", system-ui, sans-serif; border: 1px solid #d6d6d2; border-radius: 9px; padding: 6px 10px; min-height: 38px; color: var(--ink); background: #fff; }
.rows { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; }
.r { display: flex; align-items: center; gap: 12px; padding: 10px 0; border-top: 1px solid var(--line-soft); }
.list .r { padding: 10px 18px; }
.r.bad { background: var(--red-soft); }
.r.past { opacity: .8; }
.date { flex: 0 0 56px; display: flex; flex-direction: column; font-size: 13px; line-height: 1.25; font-variant-numeric: tabular-nums; }
.thumb { flex: 0 0 56px; height: 56px; border-radius: 8px; overflow: hidden; background: #1f2a26; color: #fff; display: flex; align-items: center; justify-content: center; }
.thumb :deep(img), .thumb :deep(video), .thumb img, .thumb video { width: 100%; height: 100%; object-fit: cover; display: block; }
.body { flex: 1 1 220px; min-width: 0; display: flex; flex-direction: column; gap: 4px; }
.body input { min-height: 34px; padding: 5px 9px; }
.name { font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.acts { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
@media (max-width: 640px) {
	.r { flex-wrap: wrap; }
	.acts { width: 100%; }
}
</style>
