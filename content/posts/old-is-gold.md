+++
title = "Back to Basics"
date = "2026-12-02"
[taxonomies]
tags=["Software Engineering"]
+++

I wanted to get back and go deep in my curiosity in core programming skills so I generated some ideas / questions to dive into as projects

 # Systems Launchpads — Shortlist + Starter Research
 
 Each project has **"google these first"** questions — the ones that get you from zero to writing code. They're phrased as actual search queries, ordered so each answer unblocks the next.
 
 ---
 
 ## 1. What does a service mesh sidecar actually do to my packets?
 
 **Build:** Transparent TCP proxy using iptables REDIRECT + `SO_ORIGINAL_DST`.
 **Language:** C or Odin
 **Scope:** TCP only, no TLS, no HTTP parsing. `epoll` + splice bytes both ways. ~250 lines.
 
 ### Google these first
 1. `iptables REDIRECT vs DNAT vs TPROXY difference` — you need to know which one you're using and why REDIRECT is the easy mode
 2. `SO_ORIGINAL_DST getsockopt example C` — this is the single API that makes the whole project work; find a code sample
 3. `istio-iptables.sh explained` or `istio sidecar iptables rules 15001 15006` — read the actual rules Istio installs, they're your spec
 4. `iptables owner uid-owner module` — this is how you stop the proxy's own traffic looping back; search specifically for how Istio excludes uid 1337
 5. `epoll example tcp proxy C` — get a working event loop skeleton before adding any of the above
 6. `splice vs read write zero copy socket Linux` — optional, but tells you how real proxies move bytes
 7. `network namespace veth pair tutorial` — so you can test this without touching your real network stack
 
 ### Open questions to carry into the project
 - How does the proxy recover the original destination after iptables rewrote it?
 - Why does Istio need separate inbound (15006) and outbound (15001) ports rather than one?
 - What's the measurable latency cost of one extra userspace hop?
 
 ---
 
 ## 2. How does Envoy actually get its config?
 
 **Build:** Minimal xDS control plane that serves real Envoy.
 **Language:** Go, or C using the REST/JSON xDS variant
 **Scope:** Static LDS + CDS responses first. Point actual `envoy -c bootstrap.yaml` at it — that's your test harness.
 
 ### Google these first
 1. `envoy static bootstrap config yaml minimal example` — get Envoy running with a hardcoded config *before* touching xDS at all
 2. `envoy xDS protocol documentation` — the official xDS protocol doc is genuinely good; read the "Variants of the xDS Transport Protocol" section
 3. `envoy xDS REST JSON polling example` — the REST variant is how you skip gRPC entirely for v1
 4. `envoy DiscoveryRequest DiscoveryResponse version_info nonce` — this is the ACK/NACK mechanism, the core thing to understand
 5. `envoy xDS resource ordering CDS EDS LDS RDS make before break` — explains why ordering matters and what breaks without it
 6. `go-control-plane example server` — the reference implementation; read it even if you write your own
 7. `envoy admin interface config_dump` — your debugging lifeline; lets you see exactly what config Envoy thinks it has
 8. `envoy -l debug xds logs` — how to make Envoy tell you why it rejected your config
 
 ### Open questions to carry into the project
 - SotW vs Delta xDS — what scaling problem does Delta solve?
 - What happens when Envoy NACKs a config? (it keeps the old one — why is that the critical safety property?)
 - Why does ADS exist at all?
 
 ---
 
 ## 3. Why is HTTP/2 multiplexing hard?
 
 **Build:** HTTP/2 frame parser, then a minimal server.
 **Language:** C or Odin — pure byte parsing
 **Scope:** Frames + HPACK static table only + respond to one GET. Skip push and priority.
 
 ### Google these first
 1. `RFC 9113 HTTP/2 frame format` — go straight to the RFC's frame layout diagram, it's your struct definition
 2. `HTTP/2 connection preface magic string PRI * HTTP/2.0` — the first 24 bytes you must handle; trivial but you'll be stuck without it
 3. `RFC 7541 HPACK static table` — the 61-entry static table; you can hardcode it and skip dynamic entirely for v1
 4. `HPACK integer representation prefix encoding` — the variable-length int encoding, genuinely the fiddliest part of the whole project
 5. `HTTP/2 SETTINGS frame handshake minimum required` — what you must send/ack before anything else works
 6. `nghttp2 h2load command` or `curl --http2-prior-knowledge` — your test clients; prior-knowledge mode lets you skip TLS/ALPN
 7. `HTTP/2 flow control WINDOW_UPDATE explained` — read before you wonder why your server stalls at 65535 bytes
 8. `wireshark decode HTTP/2 cleartext` — seeing real frames on the wire beats reading about them
 
 ### Open questions to carry into the project
 - Why does HPACK need a connection-wide dynamic table, and what attack does that enable?
 - What is the flow control window actually protecting against?
 - Why doesn't HTTP/2 solve TCP head-of-line blocking?
 
 ---
 
 ## 4. Why is Arabic text rendering considered hard?
 
 **Build:** Arabic contextual shaper — codepoints in, correct presentation forms out.
 **Language:** C or Odin
 **Scope:** No fonts. Map codepoints to presentation forms and print to a terminal. ~400 lines.
 
 ### Google these first
 1. `Unicode ArabicShaping.txt format` — this file *is* your data source; understanding its columns is step one
 2. `Arabic joining types D R L U C transparent` — the four joining classes plus transparent; determines everything
 3. `Unicode Arabic Presentation Forms B block FE70` — the actual codepoints you're mapping to
 4. `Arabic shaping algorithm isolated initial medial final rules` — the decision table for picking a form from context
 5. `Unicode Standard chapter 9 Arabic` — the normative prose; the shaping section is short and worth reading in full
 6. `lam alef ligature mandatory FEFB` — the one special case you can't derive from the general rules
 7. `UTF-8 decoder C example` — you need codepoints, not bytes; get this working and tested first
 8. `harakat diacritics Unicode combining marks Arabic` — these are the "transparent" chars that must not break joining context
 
 ### Open questions to carry into the project
 - How do you determine joining class from `ArabicShaping.txt` programmatically?
 - Which characters are transparent, and what goes wrong if you don't skip them?
 - Why does Unicode even *have* a presentation forms block if shaping is supposed to be the font's job?
 
 ---
 
 ## 5. Can a proxy detect bidi URL spoofing?
 
 **Build:** Filter that flags Arabic/RTL homograph and bidi-override attacks in URLs and headers.
 **Language:** C, or a proxy-wasm Envoy filter
 **Scope:** Detect-and-log first, block second. Sits exactly at the intersection of your two interests and is genuinely underserved.
 
 ### Google these first
 1. `RTL override U+202E filename spoofing attack` — the classic, most legible version of the attack; start here for intuition
 2. `IDN homograph attack examples` — the broader attack class you're defending against
 3. `punycode RFC 3492 encoding example` — how non-ASCII domains are actually transmitted
 4. `IDNA2008 RFC 5891 vs IDNA2003 differences` — the normalization rules and what each version forbids
 5. `UTS 39 confusables.txt Unicode security mechanisms` — the official confusable-character data file; your detection table
 6. `UTS 39 restriction levels mixed script detection` — gives you a ready-made policy framework instead of inventing one
 7. `Chrome IDN display policy spoof checks` — browsers already solved a version of this; read their heuristics
 8. `Unicode bidi control characters list 202A 202E 2066 2069` — the specific codepoints to flag
 9. `proxy-wasm SDK getting started filter example` — only if going the Envoy filter route; get a header-adding filter working first
 
 ### Open questions to carry into the project
 - How does punycode encode Arabic domains, and what does IDNA2008 normalization prevent?
 - How do RTL override characters make a URL *display* as one domain but *resolve* to another?
 - What subset of UTS #39 confusable detection is realistically implementable in a proxy hot path?
 
 ---
 
 ## Notes on all five
 
 - **Research order matters.** The queries above are sequenced so each answer unblocks the next. Resist jumping to #5 before #1 works.
 - **Get a hello-world running before researching deeply.** For #2 that means static-config Envoy; for #3 a frame parser that only handles SETTINGS; for #4 a UTF-8 decoder. Momentum beats completeness.
 - Write the README's first line as **the question**, not the feature list.
 - Keep a `NOTES.md` of what surprised you — for #2 that means the actual on-the-wire ACK/NACK sequence. That file is what makes the repo worth reading.
 - One file, no build system, until it genuinely hurts.
 - Stop at *"I understand it now,"* not at *"it's production ready."*
