# Tencent Video (腾讯视频) Overseas

Module: [`tencent_video_overseas.sgmodule`](../tencent_video_overseas.sgmodule)

Goal: watch region-locked v.qq.com titles from overseas, using the China proxy only for the
region check. Pages, APIs and the video stream stay direct.

## Region checks (tested 2026-12-15 from Canada, China exit = Vnet)

| Host | Used by | Direct | Via China |
|---|---|---|---|
| `vv`, `vv6`, `bkvv`, `h5vv`, `h5vv6` `.video.qq.com` (`/getinfo`, `/getvinfo`) | app / H5 play API | `code 80.1` 您所在区域暂无此内容版权 | `code 0.2` (OK) |
| `vd6.l.qq.com/vinfo_proxy` | web player (v.qq.com) | player error `70013080` | plays |
| `vi.l.qq.com` | app (kept from `cn-proxy.conf`) | not verified from the Mac | |

Probe for a locked vid (`k4102b5k1da`, from cover `mzc002000s9f77y`):
`https://vv.video.qq.com/getinfo?vids=k4102b5k1da&platform=11001&otype=ojson&defn=shd`
returns `em`/`code` and the `ip` that the server saw. A free vid returns `0.0` either way.

These are small JSON requests on their own hosts, so whole-host rules work without MITM.

## Direct (verified)

The video segments come from `apd-*.v.smtcdns.com` and `lts*.qq.com` (for example `ltsyd.qq.com`); the
URL paths include `moviets.tc.qq.com`. Free titles play fully direct. Locked titles play direct once
only the region check goes through China.

## Notes

- Two ways to use this: the module (one file holding both the China and DIRECT rules), or the rule-sets
  `cn-proxy.conf` (China) + `cn-direct.conf` (DIRECT). A rule-set can't mix policies: every line uses the
  RULE-SET line's policy. `cn-direct.conf` excludes `*vv*.video.qq.com` with an `AND`/`NOT` rule, so the
  two rule-sets work in either order (checked live with cn-direct listed first).
- Module rules come before profile rules, so the module doesn't depend on rule-set order either. It also takes precedence over `cn-proxy.conf`'s `USER-AGENT,QQ*`
  for Tencent Video hosts.
- The Mac profile has the same three region-check rules in `[Rule]` (`vd*.l.qq.com`, `*vv*.video.qq.com`,
  `vi.l.qq.com` -> "Vnet - China"); the web only needs `vd6.l.qq.com`, the Mac app needs `*vv*.video.qq.com`.
- Mac app (`QQLive.app`, `com.tencent.tenvideo` 2.195): region check is `vv.video.qq.com` (HTTPS) plus
  `http://h5vv.video.qq.com/getlogo`; both covered by `*vv*.video.qq.com`. Its video downloader connects to
  raw IPs and ignores the system proxy (seen with `nettop`), so the stream is direct regardless of rules; with
  the check via China it still got a Singapore server (43.159.77.29, 65 ms). `fairplay.l.qq.com` (DRM) was not
  needed for the title tested.
- `cn-proxy.conf` carries the same region-check hosts for profiles that use it. Rule-set files accept
  `URL-REGEX`, `USER-AGENT` and `DOMAIN-WILDCARD` (checked live with `rule match`); a policy name on a
  rule-set line (as in `USER-AGENT,QQ*,China`) is ignored and the RULE-SET's policy applies.
- WeTV (`com.tencent.qqlivei18n`) is the international app and doesn't need this.
