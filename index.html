import asyncio
import json
import os
import random
import re
import subprocess
import sys
import time

for mod, pkg in [("discord", "discord.py-self"), ("aiohttp", "aiohttp")]:
    try:
        __import__(mod)
    except Exception:
        try:
            subprocess.check_call([sys.executable, "-m", "pip", "install", pkg])
        except Exception as e:
            print(f"[+] pip failed ({pkg}): {e}")

import discord
from discord.http import Route

try:
    import discord.state as _s
    _orig = _s.ConnectionState.parse_ready_supplemental

    def _safe(self, data):
        try:
            return _orig(self, data)
        except Exception:
            return None

    _s.ConnectionState.parse_ready_supplemental = _safe
except Exception:
    pass

TOKEN = os.environ.get("DISCORD_TOKEN", "").strip()
SKIP_WORDS = {"كلمه", "كلمة"}

def dl_dir():
    for p in ("/storage/emulated/0/Download", "/sdcard/Download", os.path.join(os.path.expanduser("~"), "Downloads"), os.getcwd()):
        if os.path.isdir(p):
            return p
    return os.getcwd()

DL = dl_dir()
WORDS_PATH = os.path.join(DL, "جمل.txt")
CFG_PATH = os.path.join(DL, "config.json")

R = "\033[91m"
G = "\033[92m"
Y = "\033[93m"
B = "\033[94m"
M = "\033[95m"
C = "\033[96m"
X = "\033[0m"

def clr():
    os.system("cls" if os.name == "nt" else "clear")

def is_skipped_message(content):
    cleaned = re.sub(r"<@!?\d+>", "", content or "").strip()
    tokens = re.findall(r"[^\s]+", cleaned)
    return any(tok in SKIP_WORDS for tok in tokens)

def read_words():
    if not os.path.exists(WORDS_PATH):
        return []
    with open(WORDS_PATH, "r", encoding="utf-8") as f:
        return [ln.strip() for ln in f if ln.strip()]

def add_word(line):
    clean = line.strip()
    if not clean:
        return False
    if clean in read_words():
        return False
    os.makedirs(os.path.dirname(WORDS_PATH), exist_ok=True)
    with open(WORDS_PATH, "a", encoding="utf-8") as f:
        f.write(clean + "\n")
    return True

def read_cfg():
    if not os.path.exists(CFG_PATH):
        return None
    try:
        with open(CFG_PATH, "r", encoding="utf-8") as f:
            d = json.load(f)
        if d.get("cids"):
            return d
    except Exception:
        pass
    return None

def write_cfg(uids, cids, delay):
    os.makedirs(os.path.dirname(CFG_PATH), exist_ok=True)
    with open(CFG_PATH, "w", encoding="utf-8") as f:
        json.dump(
            {
                "uids": [str(x) for x in uids],
                "cids": [int(x) for x in cids],
                "delay": float(delay),
            },
            f,
            indent=2,
        )

def parse_ids(raw):
    out = []
    for x in re.findall(r"\d+", raw or ""):
        if x not in out:
            out.append(x)
    return out

def ask_yn(msg):
    while True:
        v = input(f"{C}{msg}{X} ").strip().lower()
        if v in ("نعم", "yes", "y", "1"):
            return True
        if v in ("لا", "no", "n", "2"):
            return False
        print(f"{R}[+] اكتب نعم او لا{X}")

def words_loop():
    while True:
        clr()
        line = input(f"{M}[+] حط الجملة (انتر للرجوع):{X} ").strip()
        if not line:
            clr()
            return
        if add_word(line):
            print(f"{G}[+] تم{X}")
        else:
            print(f"{Y}[+] مكرر - لم يتم الحفظ{X}")
        time.sleep(0.7)

async def run_mode(mode, token, uids, cids, delay):
    clr()
    words = read_words()
    if not words:
        print(f"{R}[+] ملف جمل.txt فارغ{X}")
        return

    uid_list = [str(x) for x in uids]
    uid_set = set(uid_list)
    tags = " ".join(f"<@{u}>" for u in uid_list)
    cid_set = set(int(x) for x in cids)
    seen_ids = set()

    try:
        client = discord.Client(bot=False)
    except TypeError:
        client = discord.Client()

    async def send_msg(cid, content, reply_id=None, mention_users=None):
        payload = {"content": content}
        if mention_users:
            payload["allowed_mentions"] = {"users": list(mention_users)}
        if reply_id:
            payload["message_reference"] = {"message_id": str(reply_id)}
        return await client.http.request(
            Route("POST", "/channels/{channel_id}/messages", channel_id=int(cid)),
            json=payload,
        )

    async def edit_msg(cid, mid, content, mention_users=None):
        payload = {"content": content}
        if mention_users:
            payload["allowed_mentions"] = {"users": list(mention_users)}
        return await client.http.request(
            Route("PATCH", "/channels/{channel_id}/messages/{message_id}", channel_id=int(cid), message_id=str(mid)),
            json=payload,
        )

    async def delete_msg(cid, mid):
        await asyncio.sleep(random.uniform(1.0, 2.0))
        try:
            await client.http.request(
                Route("DELETE", "/channels/{channel_id}/messages/{message_id}", channel_id=int(cid), message_id=str(mid))
            )
        except Exception:
            pass

    async def spam_worker():
        i = 0
        while True:
            cur = [w for w in (read_words() or words) if not is_skipped_message(w)]
            if not cur:
                await asyncio.sleep(delay)
                continue
            line = cur[i % len(cur)]
            content = f"{tags} {line}".strip() if tags else line
            for cid in cids:
                try:
                    res = await send_msg(cid, content, mention_users=uid_list if uid_list else None)
                    print(f"{G}[+] {cid} -> {content}{X}")
                    mid = (res or {}).get("id")
                    if mode == 2 and mid:
                        asyncio.create_task(delete_msg(cid, mid))
                    elif mode == 5 and mid:
                        for step in range(1, 6):
                            await asyncio.sleep(delay)
                            cur_e = [w for w in (read_words() or cur) if not is_skipped_message(w)]
                            next_line = cur_e[(i + step) % len(cur_e)]
                            edited = f"{tags} {next_line}".strip() if tags else next_line
                            await edit_msg(cid, mid, edited, mention_users=uid_list if uid_list else None)
                            print(f"{Y}[+] تعديل {step}/5 -> {edited}{X}")
                except Exception as e:
                    print(f"{R}[+] {e}{X}")
            i += 1
            await asyncio.sleep(delay)

    reply_idx = [0]

    async def handle_incoming(d):
        if mode not in (3, 4):
            return
        mid = str(d.get("id") or "")
        if not mid or mid in seen_ids:
            return
        seen_ids.add(mid)
        if len(seen_ids) > 4000:
            for k in list(seen_ids)[:2000]:
                seen_ids.discard(k)

        try:
            cid = int(d.get("channel_id", 0))
        except Exception:
            return
        if cid not in cid_set:
            return

        author = d.get("author") or {}
        aid = str(author.get("id") or "")
        my_id = str(getattr(client.user, "id", "") or "")
        if (
            not aid
            or aid == my_id
            or author.get("bot")
            or author.get("system")
            or d.get("webhook_id")
            or d.get("application_id")
        ):
            return

        content = d.get("content") or ""
        if is_skipped_message(content):
            return

        ref_msg = d.get("referenced_message") or {}
        ref_author = str((ref_msg.get("author") or {}).get("id") or "") if isinstance(ref_msg, dict) else ""

        if mode == 3:
            targets = uid_set | ({my_id} if my_id else set())
            is_mention = any((f"<@{t}>" in content) or (f"<@!{t}>" in content) for t in targets)
            is_reply = ref_author in targets
            if not (is_mention or is_reply):
                return

        cur = [w for w in (read_words() or words) if not is_skipped_message(w)]
        if not cur:
            return
        line = cur[reply_idx[0] % len(cur)]
        reply_idx[0] += 1

        try:
            await send_msg(cid, line, reply_id=mid)
            print(f"{C}[+] رد على {aid}: {line}{X}")
            if delay > 0:
                await asyncio.sleep(delay)
        except Exception as e:
            print(f"{R}[+] {e}{X}")

    @client.event
    async def on_ready():
        clr()
        print(f"{C}[+] متصل: {client.user}{X}")
        if mode in (1, 2, 5):
            asyncio.create_task(spam_worker())

    @client.event
    async def on_socket_response(payload):
        t = payload.get("t")
        if t == "READY":
            d = payload.get("d") or {}
            if d.get("session_id") and not getattr(client, "_started", False):
                client._started = True
                clr()
                print(f"{C}[+] متصل: {d.get('user', {}).get('username', '')}{X}")
                if mode in (1, 2, 5):
                    asyncio.create_task(spam_worker())
        elif t == "MESSAGE_CREATE":
            d = payload.get("d") or {}
            asyncio.create_task(handle_incoming(d))

    try:
        await client.start(token)
    except discord.LoginFailure:
        print(f"{R}[+] التوكن غير صالح{X}")
    except Exception as e:
        print(f"{R}[+] {e}{X}")

def setup_mode(mode):
    token = TOKEN
    if not token:
        clr()
        token = input(f"{Y}[+] حط التوكن:{X} ").strip()
        if not token:
            print(f"{R}[+] التوكن مطلوب{X}")
            return

    clr()
    cfg = read_cfg()
    if cfg and ask_yn("[+] هل تريد استخدام المعلومات السابقة؟ ( نعم - لا )"):
        saved_uids = cfg.get("uids") or []
        if mode in (1, 2, 5) and not saved_uids:
            print(f"{Y}[+] المعلومات السابقة ما فيها ايدي - ادخل الايديات:{X}")
            while True:
                saved_uids = parse_ids(input(f"{Y}[+] حط الايديات:{X} "))
                if saved_uids:
                    break
                print(f"{R}[+] لازم تحط ايدي واحد على الاقل{X}")
        asyncio.run(run_mode(mode, token, saved_uids, cfg.get("cids") or [], cfg.get("delay", 1.0)))
        return

    uids = []
    if mode in (1, 2, 5):
        while True:
            clr()
            uids = parse_ids(input(f"{Y}[+] حط الايديات:{X} "))
            if uids:
                break
            print(f"{R}[+] لازم تحط ايدي واحد على الاقل{X}")
            time.sleep(0.8)
    elif mode == 3:
        clr()
        uids = parse_ids(input(f"{Y}[+] حط الايديات (او انتر لحسابك):{X} "))

    clr()
    while True:
        cids = [int(x) for x in parse_ids(input(f"{Y}[+] حط ايدي الرومات:{X} "))]
        if cids:
            break
        print(f"{R}[+] ايدي الرومات غير صحيح{X}")

    clr()
    while True:
        try:
            delay = float(input(f"{Y}[+] حدد الثواني بين كل رسالة:{X} ").strip())
            if delay >= 0:
                break
        except Exception:
            pass
        print(f"{R}[+] رقم غير صحيح{X}")

    clr()
    if ask_yn("[+] حفظ الاعدادات عشان ترجع لها ثاني؟ ( نعم - لا )"):
        write_cfg(uids, cids, delay)
        print(f"{G}[+] تم الحفظ{X}")
        time.sleep(0.5)

    asyncio.run(run_mode(mode, token, uids, cids, delay))

def lobby():
    while True:
        clr()
        print(f"{R}[+] 1. تسطير{X}")
        print(f"{Y}[+] 2. تسطير مع حذف رساله{X}")
        print(f"{G}[+] 3. تسطير يرد على شخص يمنشنك{X}")
        print(f"{C}[+] 4. تسطير ريبلي الجميع{X}")
        print(f"{M}[+] 5. تسطير وتعديل{X}")
        print(f"{B}[+] 6. الكلمات{X}")
        ch = input(f"{M}[+] اختر:{X} ").strip()
        if ch in ("1", "2", "3", "4", "5"):
            setup_mode(int(ch))
            break
        if ch == "6":
            words_loop()

if __name__ == "__main__":
    lobby()
