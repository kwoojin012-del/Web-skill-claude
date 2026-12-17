---
name: web-test-recorder
description: Run and test a web page or app the user hands over (a single .html file, or an HTML front end plus a small backend such as server.py / server.js), drive it like a real user in headless Chrome, and record an mp4 of the run so the user can watch it work. Use this whenever the user gives you a web file or project (or you just built one) and says anything like "test it", "run it", "does it work?", "show me", "record a video", "실행해봐", "테스트해줘", "영상 찍어서 보여줘", "녹화", or whenever you want to verify your own web work before delivering it, even if they never mention recording. Starts servers by itself, stubs what the offline sandbox can't reach, reports JS errors / failed requests / check results, and produces an mp4 plus a contact-sheet image you can inspect. Runs only on Claude.
---

# Web test recorder

Many users work from a phone or tablet and cannot easily run what you build. A short video plus a PASS/FAIL
report is the fastest proof that it works. Driving the real UI with real key presses also finds bugs that
reading the code does not (e.g. a `keydown` handler that returns `false` and silently blocks typing).

`record.py` (full source at the end of this file; it is the only script, nothing else to install) does the plumbing: starts the server, opens headless Chrome, runs your
scenario, records the screen, converts to mp4, collects errors. Always run it in ONE bash call: servers it
starts die when the call ends.

## Setup (once per conversation)
Write the code block under "record.py source" (end of this file) verbatim to `/home/claude/record.py`
(create_file, or a quoted heredoc in bash). Everything below then works as written.

## Workflow
1. Locate the project (unzip uploads into `/home/claude/proj` first). Entry = a folder or one `.html` file.
2. Look first: `python3 /home/claude/record.py PROJECT --inspect` prints the title, visible text, every button /
   input / select with its id, console errors, and a screenshot (`view` it). Use the ids in your scenario.
3. Work out what the sandbox lacks (no internet): see *Stubbing*. Decide what to fake before recording.
4. Write `steps.json`, one realistic user journey, 8-20 steps, so the video stays under ~45 s.
5. Record: `python3 /home/claude/record.py PROJECT --scenario steps.json --out /mnt/user-data/outputs/demo.mp4`
   (add `--stub-bin DIR`, `--viewport 390x844 --touch` for phones; default 1180x820 is a tablet).
6. `view` the contact sheet and screenshots it prints. Read the REPORT. The video can look wrong while the
   checks pass, so look at it.
7. On `RESULT: FAIL` or visible problems: fix the project, re-run. Repeat until it passes.
8. `present_files` the mp4 (and any project files you changed). Reply briefly in the user's language.

## Scenario steps (JSON list; each step is `{"action": args, "note": "optional label"}`)
| action | args | notes |
|---|---|---|
| goto | "/path" or URL | omit and the entry page is opened for you |
| click, dblclick, hover, tap | selector | |
| type | [selector, text] | real key presses; use for text inputs |
| fill | [selector, text] | sets the value directly, no key events |
| select | [selector, value] | |
| check, uncheck | selector | |
| press | [selector, key] | e.g. "Enter", "Tab" |
| key | key | to the focused element |
| wait | ms | |
| wait_for | [selector, timeout_ms?] | |
| wait_text | [selector, text, timeout_ms?] | polls textContent / value; use for slow jobs |
| drag | [selector, dx, dy, fx?, fy?] | mouse drag from a point inside the element (sliders, canvases) |
| scroll | pixels | |
| mock | [url_glob, {status?, json or body, content_type?}] | put before `goto`; fakes external requests |
| screenshot | name | |
| eval | js expression | prints the result |
| expect_text | [selector, text] | check: element text contains text |
| expect_value | [selector, value] | check: input value equals |
| expect_visible | selector | |
| expect_count | [selector, n] | |
| expect_eval | js expression | check: truthy. Video playing: `(()=>{const v=document.querySelector('video');return !!v&&v.readyState>=3&&v.currentTime>0})()` |

JS in `eval` / `expect_eval` must be an expression (not a function); promises are awaited, 15 s limit.
For logic beyond this, pass `--scenario file.py` defining `run(page, ctx)` (Playwright sync `page`;
`ctx.shot(name)`, `ctx.check(ok, msg)`, `ctx.log(msg)`, `ctx.base`). Example scenario:

```json
[
  {"mock": ["https://api.example.com/**", {"json": {"items": [1, 2, 3]}}], "note": "fake an external API (the sandbox has no internet)"},
  {"goto": "/"},
  {"type": ["#search", "hello"], "note": "real key presses catch broken keydown handlers"},
  {"press": ["#search", "Enter"]},
  {"wait_for": ".result"},
  {"expect_text": [".result", "hello"]},
  {"select": ["#quality", "720"]},
  {"click": "#save"},
  {"wait_text": ["#status", "done", 60000]},
  {"expect_eval": "(()=>{const v=document.querySelector('video');return !!v&&v.readyState>=3&&v.currentTime>0})()"},
  {"screenshot": "end"}
]
```

Options: `--slow MS` pause between actions (default 300), `--hold S` last-frame time, `--timeout S` per action,
`--keep-going` continue after a failed step, `--max-seconds S` abort a stuck run (default 200; exit code 3, the message names the stuck step), `--no-cursor`, `--env KEY=VAL`, `--static` (never start a backend).

## Stubbing (the sandbox has no internet)
- Backend that shells out to a tool (yt-dlp, ffmpeg wrappers, ...): write a small fake executable in a folder
  and pass `--stub-bin folder`; it goes first on the server's PATH. Make it print realistic output and create
  a tiny real file with ffmpeg's `testsrc2` so downstream code (players, storage) is exercised for real.
- Front end calling an external API from the browser: use `mock` steps.
- Pages loading scripts/fonts from a CDN will show `request failed` entries and may break. Say so in the
  report; do not claim a full pass for features that depend on them.
- Pick a different port with `--port`; the script otherwise chooses a free one and sets `PORT`. A custom
  start command can use `{port}`: `--cmd "python3 app.py --port {port}"`.

## Environment facts
- Playwright (Python) and Chrome are preinstalled. The script uses `/opt/google/chrome/chrome`: Playwright's
  bundled Chromium cannot play H.264/AAC, so `<video>` elements would stay blank.
- `ffmpeg` exists. Screen recordings have no audio.
- The shell may be plain `sh`: no `{a,b}` brace expansion in `cp`; use explicit paths or `bash -c`.
- Files for the user go in `/mnt/user-data/outputs` and must be shared with `present_files`.

## Reporting to the user
Lead with the result in one or two sentences. Be explicit about what was faked ("the video uses a fake
downloader and a test pattern, not the real service") so a green run is not mistaken for production proof.
Mention bugs you found and fixed and which files changed. Keep it short; they are probably on a phone.

## record.py source
Save verbatim as `/home/claude/record.py`.

```python
#!/usr/bin/env python3
"""Run a web project in headless Chrome, drive it with a scenario, and record an mp4.

  record.py PROJECT --inspect                        # list buttons/inputs, errors, screenshot (no video)
  record.py PROJECT --scenario steps.json --out demo.mp4

PROJECT is a folder or a single .html file. If the folder has server.py / app.py / server.js / app.js it is
started automatically with PORT=<free port> (override with --cmd "python3 x.py {port}"); otherwise the
folder is served statically. Prints a REPORT (JS errors, failed requests, checks, RESULT: PASS/FAIL).
Scenario = JSON list of steps (see SKILL.md) or a .py file defining run(page, ctx).
"""
import argparse, glob, json, math, os, signal, socket, subprocess, sys, tempfile, threading, time
from functools import partial
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

CHROME = '/opt/google/chrome/chrome'  # real Chrome plays H.264/AAC; Playwright's bundled Chromium does not
CURSOR = """(()=>{const d=document.createElement('div');d.style.cssText='position:fixed;z-index:2147483647;width:22px;height:22px;border-radius:50%;background:rgba(255,60,60,.55);border:2px solid #fff;pointer-events:none;left:-50px;top:-50px;transform:translate(-50%,-50%)';
addEventListener('DOMContentLoaded',()=>document.body&&document.body.append(d));addEventListener('mousemove',e=>{d.style.left=e.clientX+'px';d.style.top=e.clientY+'px'},true)})();"""


def free_port():
    s = socket.socket(); s.bind(('127.0.0.1', 0)); p = s.getsockname()[1]; s.close(); return p


def wait_port(port, proc=None, timeout=25):
    end = time.time() + timeout
    while time.time() < end:
        if proc and proc.poll() is not None: return False
        try: socket.create_connection(('127.0.0.1', port), 0.3).close(); return True
        except OSError: time.sleep(0.25)
    return False


def stop(p):
    if p and p.poll() is None:
        try: os.killpg(p.pid, signal.SIGTERM); p.wait(5)
        except Exception:
            try: os.killpg(p.pid, signal.SIGKILL)
            except Exception: pass


def detect(root):
    for f, c in (('server.py', 'python3 server.py'), ('app.py', 'python3 app.py'), ('server.js', 'node server.js'), ('app.js', 'node app.js')):
        if (root / f).exists(): return c


def jsx(e, ms=15000):  # evaluate a JS *expression*; promises are awaited, but never forever
    return f"()=>Promise.race([Promise.resolve({e}),new Promise((_,j)=>setTimeout(()=>j(new Error('js timed out')),{ms}))])"


class Quiet(SimpleHTTPRequestHandler):
    def log_message(self, *a): pass


class Ctx:
    def __init__(s, base, shots): s.base, s.shots, s.page, s.checks, s.cur = base, shots, None, [], 'startup'
    def log(s, m): print('   ' + str(m), flush=True)
    def shot(s, name):
        p = str(s.shots / (name + '.png')); s.page.screenshot(path=p); s.log('screenshot: ' + p); return p
    def check(s, ok, msg): s.checks.append((bool(ok), msg)); s.log(('PASS ' if ok else 'FAIL ') + msg)


def do(c, st):
    k = next(x for x in st if x != 'note'); v = st[k]; a = v if isinstance(v, list) else [v]; p = c.page
    if k == 'goto': p.goto(a[0] if '://' in a[0] else c.base + a[0])
    elif k == 'click': p.click(a[0])
    elif k == 'dblclick': p.dblclick(a[0])
    elif k == 'hover': p.hover(a[0])
    elif k == 'tap': p.tap(a[0])
    elif k == 'type': p.click(a[0]); p.keyboard.type(str(a[1]), delay=40)  # real key events
    elif k == 'fill': p.fill(a[0], str(a[1]))                                 # no key events
    elif k == 'select': p.select_option(a[0], str(a[1]))
    elif k == 'check': p.check(a[0])
    elif k == 'uncheck': p.uncheck(a[0])
    elif k == 'press': p.press(a[0], a[1])
    elif k == 'key': p.keyboard.press(a[0])
    elif k == 'wait': p.wait_for_timeout(int(a[0]))
    elif k == 'wait_for': p.wait_for_selector(a[0], timeout=int(a[1]) if len(a) > 1 else None)
    elif k == 'wait_text':
        p.wait_for_function('([s,t])=>{const e=document.querySelector(s);return !!e&&((e.value??e.textContent)||"").includes(t)}',
                            arg=[a[0], a[1]], timeout=int(a[2]) if len(a) > 2 else 60000)
    elif k == 'drag':  # [selector, dx, dy, fx=.5, fy=.5]
        b = p.locator(a[0]).bounding_box()
        x = b['x'] + b['width'] * (float(a[3]) if len(a) > 3 else .5); y = b['y'] + b['height'] * (float(a[4]) if len(a) > 4 else .5)
        p.mouse.move(x, y); p.mouse.down(); p.mouse.move(x + float(a[1]), y + float(a[2]), steps=15); p.mouse.up()
    elif k == 'scroll': p.mouse.wheel(0, int(a[0]))
    elif k == 'mock':  # [url_glob, {"status":200,"json":{...}} or {"body":"...","content_type":"text/html"}] -- put before goto
        sp = a[1]
        p.route(a[0], lambda route, request, sp=sp: route.fulfill(status=sp.get('status', 200), content_type=sp.get('content_type', 'application/json'),
                                                 body=sp['body'] if 'body' in sp else json.dumps(sp.get('json'))))
    elif k == 'screenshot': c.shot(str(a[0]))
    elif k == 'eval': c.log('eval -> ' + json.dumps(p.evaluate(jsx(a[0])), ensure_ascii=False)[:300])
    elif k == 'expect_text': t = p.inner_text(a[0]); c.check(str(a[1]) in t, f'{a[0]} contains {a[1]!r} (got {t[:60]!r})')
    elif k == 'expect_value': t = p.input_value(a[0]); c.check(t == str(a[1]), f'{a[0]} value == {a[1]!r} (got {t[:60]!r})')
    elif k == 'expect_visible': c.check(p.is_visible(a[0]), f'{a[0]} is visible')
    elif k == 'expect_count': n = p.locator(a[0]).count(); c.check(n == int(a[1]), f'count({a[0]}) == {a[1]} (got {n})')
    elif k == 'expect_eval': c.check(p.evaluate(jsx(a[0])), 'js is truthy: ' + a[0][:80])
    else: raise ValueError('unknown action: ' + k)


def inspect(pg, c):
    i = pg.evaluate("""()=>{const q='button,a[href],input,select,textarea,[onclick],[role=button],video,canvas,audio';
    const vis=e=>{const r=e.getBoundingClientRect();return r.width>0&&r.height>0};
    return {title:document.title,text:document.body.innerText.slice(0,500),els:[...document.querySelectorAll(q)].slice(0,60).map(e=>({tag:e.tagName.toLowerCase(),id:e.id,type:e.type||'',text:(e.innerText||e.value||e.placeholder||'').trim().slice(0,40),vis:vis(e)}))}}""")
    print('title:', i['title']); print('text:', i['text'].replace('\n', ' | ')[:500])
    for e in i['els']: print('  ', e['tag'] + ('#' + e['id'] if e['id'] else ''), e['type'], repr(e['text']), '' if e['vis'] else '(hidden)')
    c.shot('inspect')


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument('project'); ap.add_argument('--scenario'); ap.add_argument('--out'); ap.add_argument('--inspect', action='store_true')
    ap.add_argument('--cmd'); ap.add_argument('--static', action='store_true'); ap.add_argument('--port', type=int, default=0)
    ap.add_argument('--stub-bin', help='dir with fake CLIs put first on PATH for the server'); ap.add_argument('--env', action='append', default=[])
    ap.add_argument('--viewport', default='1180x820'); ap.add_argument('--slow', type=int, default=300, help='ms between actions')
    ap.add_argument('--touch', action='store_true'); ap.add_argument('--no-cursor', action='store_true')
    ap.add_argument('--timeout', type=int, default=20, help='default per-action timeout (s)'); ap.add_argument('--hold', type=float, default=1.5)
    ap.add_argument('--keep-going', action='store_true', help='continue after a failed step')
    ap.add_argument('--max-seconds', type=int, default=200, help='abort a stuck run (bash calls die at 300 s)')
    A = ap.parse_args()

    proj = Path(A.project).resolve()
    root, entry = (proj.parent, '/' + proj.name) if proj.is_file() else (proj, '/')
    out = Path(A.out or ('/mnt/user-data/outputs/test-run.mp4' if Path('/mnt/user-data/outputs').is_dir() else 'test-run.mp4')).resolve()
    work = Path(tempfile.mkdtemp(prefix='wtr-')); shots = work / 'shots'; shots.mkdir()
    port = A.port or free_port()
    env = dict(os.environ, PORT=str(port), PYTHONUNBUFFERED='1')
    if A.stub_bin: env['PATH'] = str(Path(A.stub_bin).resolve()) + os.pathsep + env['PATH']
    for kv in A.env: k, _, v = kv.partition('='); env[k] = v
    cmd = None if (A.static or proj.is_file()) else (A.cmd or detect(root))
    srv = httpd = None
    if cmd:
        srv = subprocess.Popen(cmd.replace('{port}', str(port)), shell=True, cwd=root, env=env, stdout=open(work / 'server.log', 'w'),
                               stderr=subprocess.STDOUT, start_new_session=True)
        if not wait_port(port, srv):
            print('SERVER FAILED TO START:\n' + (work / 'server.log').read_text()[-1500:]); stop(srv); sys.exit(2)
        print(f'server: {cmd}  (port {port})')
    else:
        httpd = ThreadingHTTPServer(('127.0.0.1', port), partial(Quiet, directory=str(root)))
        threading.Thread(target=httpd.serve_forever, daemon=True).start(); print(f'static server: {root}  (port {port})')

    from playwright.sync_api import sync_playwright
    base = f'http://127.0.0.1:{port}'; vw, vh = (int(x) for x in A.viewport.lower().split('x'))
    c = Ctx(base, shots); issues = []; vpath = None

    def boom():
        print(f'\nTIMEOUT: still running after {A.max_seconds}s. Stuck at -> {c.cur}\nFix or remove that step and re-run.', flush=True)
        stop(srv); os._exit(3)
    wd = threading.Timer(A.max_seconds, boom); wd.daemon = True; wd.start()
    try:
        with sync_playwright() as pw:
            br = pw.chromium.launch(executable_path=CHROME if os.path.exists(CHROME) else None, slow_mo=0 if A.inspect else A.slow,
                                    args=['--no-sandbox', '--disable-dev-shm-usage', '--autoplay-policy=no-user-gesture-required'])
            kw = dict(viewport={'width': vw, 'height': vh}, has_touch=A.touch)
            if not A.inspect: kw.update(record_video_dir=str(work / 'vid'), record_video_size={'width': vw, 'height': vh})
            ctx = br.new_context(**kw); pg = ctx.new_page(); pg.set_default_timeout(A.timeout * 1000); c.page = pg
            if not (A.no_cursor or A.inspect): pg.add_init_script(CURSOR)
            pg.on('pageerror', lambda e: issues.append(f'JS error: {e}'))
            pg.on('console', lambda m: m.type == 'error' and not m.text.startswith('Failed to load resource') and issues.append(f'console.error: {m.text[:200]}'))
            pg.on('requestfailed', lambda r: 'favicon' not in r.url and 'ERR_ABORTED' not in (r.failure or '') and issues.append(f'request failed: {r.url[:100]} ({r.failure})'))
            pg.on('response', lambda r: r.status >= 400 and 'favicon' not in r.url and issues.append(f'HTTP {r.status}: {r.url[:100]}'))
            if A.inspect:
                pg.goto(base + entry); pg.wait_for_timeout(1200); inspect(pg, c)
            else:
                steps = None
                if A.scenario:
                    if A.scenario.endswith('.py'):
                        ns = {}; exec(compile(Path(A.scenario).read_text(), A.scenario, 'exec'), ns); steps = ns['run']
                    else:
                        steps = json.loads(Path(A.scenario).read_text()); steps = steps['steps'] if isinstance(steps, dict) else steps
                if steps is None: pg.goto(base + entry); pg.wait_for_timeout(2500)
                elif callable(steps): c.cur = 'run() of the .py scenario'; steps(pg, c)
                else:
                    if not any('goto' in s for s in steps):  # open the entry page after any leading mock steps
                        i = next((j for j, s in enumerate(steps) if 'mock' not in s), len(steps))
                        steps = steps[:i] + [{'goto': entry, 'note': 'open entry page'}] + steps[i:]
                    for n, st in enumerate(steps, 1):
                        c.cur = f'[{n}/{len(steps)}] ' + (st.get('note') or json.dumps(st, ensure_ascii=False))[:90]; print(c.cur, flush=True)
                        try: do(c, st)
                        except Exception as e:
                            c.check(False, f'step {n} failed: {str(e).splitlines()[0][:160]}'); c.shot(f'fail-step{n}')
                            if not A.keep_going: break
                pg.wait_for_timeout(int(A.hold * 1000)); c.shot('final')
            ctx.close(); br.close(); wd.cancel()
            vids = glob.glob(str(work / 'vid' / '*.webm')); vpath = vids[0] if vids else None
    finally:
        stop(srv)
        if httpd: httpd.shutdown()

    sheet = dur = None
    if vpath:
        out.parent.mkdir(parents=True, exist_ok=True)
        subprocess.run(['ffmpeg', '-y', '-v', 'error', '-i', vpath, '-c:v', 'libx264', '-preset', 'veryfast', '-crf', '24', '-pix_fmt', 'yuv420p',
                        '-movflags', '+faststart', '-an', str(out)], check=True)
        dur = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', str(out)]))
        step = max(1, math.ceil(dur / 12)); rows = math.ceil(math.ceil(dur / step) / 3); sheet = shots / 'sheet.jpg'
        subprocess.run(['ffmpeg', '-y', '-v', 'error', '-i', str(out), '-vf', f'fps=1/{step},scale=520:-1,tile=3x{rows}', '-frames:v', '1', str(sheet)])
    seen = []
    for i in issues:
        if i not in seen: seen.append(i)
    bad = [m for ok, m in c.checks if not ok]; js = [i for i in seen if i.startswith('JS error')]
    print('\n=== REPORT ===')
    if vpath: print(f'video: {out} ({dur:.0f}s)\ncontact sheet (view it): {sheet}')
    print(f'screenshots: {shots}')
    print('page issues: ' + ('none' if not seen else ''))
    for i in seen: print('  -', i)
    print(f'checks: {len(c.checks) - len(bad)} passed, {len(bad)} failed')
    ok = not bad and not js
    print('RESULT:', 'PASS' if ok else 'FAIL', '' if not (ok and seen) else f'(with {len(seen)} warning(s) above)')
    sys.exit(0 if ok else 1)


if __name__ == '__main__':
    main()
```
