### Hi, I'm Cameron 👋

I work in product security, and I build tools that find, reproduce and patch vulnerabilities in C and C++ code.

My main project, **nGnomes**, uses LLM agents to hunt for bugs, then proves each one with a sanitizer-backed reproducer before writing a fix. The repository is private for the time being, but I'm still using it to find and report issues in open-source projects. Everything that has been fixed or disclosed so far is listed below.

#### CVEs

| CVE | Project | What it was | Fix |
|---|---|---|---|
| [CVE-2026-134703](https://nvd.nist.gov/vuln/detail/CVE-2026-134703) | libexpat | UTF-16 conversion could split a surrogate pair and hand the application a lone high surrogate | [libexpat#1519](https://github.com/libexpat/libexpat/pull/1519) |
| [CVE-2026-139881](https://nvd.nist.gov/vuln/detail/CVE-2026-139881) | libexpat | A short read from `/dev/urandom` made the parser fall back to a guessable hash salt | [libexpat#1542](https://github.com/libexpat/libexpat/pull/1542) |

#### Bugs fixed in curl

| PR | Fix | Landed |
|---|---|---|
| [#23918](https://github.com/curl/curl/pull/23918) | http: detach borrowed headers from mime part on error | Nov 2026 |
| [#23935](https://github.com/curl/curl/pull/23935) | headers: clear headerout when the header list is reset | Nov 2026 |
| [#23950](https://github.com/curl/curl/pull/23950) | var: free local dynbuf on NUL byte error in varexpand | Nov 2026 |
| [#23951](https://github.com/curl/curl/pull/23951) | tool_help: free the engine list in tool_list_engines | Nov 2026 |
| [#23972](https://github.com/curl/curl/pull/23972) | formdata: reject file parts without a file in formadd_check | Nov 2026 |
| [#23992](https://github.com/curl/curl/pull/23992) | multi_ev: return error when Curl_multi_pollset fails in mev_assess | Nov 2026 |
| [#24034](https://github.com/curl/curl/pull/24034) | cw-pause: return error from failed EOS write in flush | Nov 2026 |
| [#24043](https://github.com/curl/curl/pull/24043) | thrdpool: end started workers when create fails | Nov 2026 |
| [#24047](https://github.com/curl/curl/pull/24047) | mime: validate subparts before freeing the part's content | Nov 2026 |
| [#23919](https://github.com/curl/curl/pull/23919) | ws: fix stalls and progress accounting with queued control frames | Nov 2026 |
| [#24200](https://github.com/curl/curl/pull/24200) | ws: reject a new CURLWS_OFFSET frame smaller than the buffer | Dec 2026 |

Still in review: [#24090](https://github.com/curl/curl/pull/24090), setopt: reject CR and LF in CURLOPT_MAIL_RCPT.

#### Get in touch

[LinkedIn](https://linkedin.com/in/camsparks)
