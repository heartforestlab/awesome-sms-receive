<div align="center">

<h1>📲 Awesome SMS Gateways</h1>

<p><b>自建短信网关、短信转发与验证码（OTP）开发工具清单</b><br/>
<i>A curated list of self-hosted SMS gateways, forwarders, and OTP tooling for developers.</i></p>

<p>
<a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
<a href="#contents"><img src="https://img.shields.io/badge/Projects-70%2B-green.svg" alt="Projects" /></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
<a href="https://awesome.re"><img src="https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e1a63e154dd8e8829/media/badge.svg" alt="Awesome" /></a>
<a href="https://github.com/heartforestlab/awesome-sms-receive/stargazers"><img src="https://img.shields.io/github/stars/heartforestlab/awesome-sms-receive?style=social" alt="Stars" /></a>
</p>

<p>⭐ 如果这份清单帮到了你，点个 <b>Star</b> 就是对我最大的鼓励！</p>
<p>⭐ If this list helps you, a <b>Star</b> is the best thank-you!</p>

<p><a href="#english">English</a> · <a href="#简体中文">简体中文</a></p>

</div>

---

<a name="english"></a>

## English

A hand-picked collection of **open-source projects for sending, receiving, and forwarding SMS on your own devices and numbers**, plus OTP verification libraries, SMPP implementations, and test tooling.

> Star counts are approximate snapshots collected in December 2026 and change over time. Please verify the latest numbers on GitHub.

### Why This List

When you need to receive a verification code in development or QA, renting a number from a commercial "SMS receiving" service is neither reliable nor compliant. A better path is to **build a small gateway with your own phone, SIM, or modem**: fully controllable, self-hosted, auditable, and suitable for automated tests.

The relevant projects are scattered across GitHub in many languages, with Chinese, English, and hardware communities barely overlapping. This list gathers them by category, and draws a clear line on what is **not** included.

### Scope & Compliance

| | Included ✅ | Not included ❌ |
| --- | --- | --- |
| Numbers | Your own device, your own SIM/eSIM, your own modem | Commercial number-rental / "SMS receiving" platforms, third-party number pools |
| Purpose | Self-hosted gateways, app OTP flows, E2E tests, protocol research | Bypassing real-name registration, bulk account signup, verification bypass |
| Tools | SMS forwarders, OTP libraries, SMPP stacks, test mocks | SMS bombers, harassment tools, SMS spoofing, fraud tooling |

> This list is an index for learning and engineering reference only. Inclusion does not imply endorsement. Verify each project's license, security and compliance before use, and always comply with local laws, carrier rules and platform terms of service — including real-name registration and anti-fraud requirements. **Use only numbers and test environments you own or are explicitly authorized to use.**

### Contents

- [Android SMS Gateways & Forwarders](#android-sms-gateways--forwarders)
- [Hardware & Modem Gateways](#hardware--modem-gateways)
- [Server-side Gateways & SMPP](#server-side-gateways--smpp)
- [OTP Verification & Code Parsing](#otp-verification--code-parsing)
- [Testing & Mock Tools](#testing--mock-tools)
- [Lists & References](#lists--references)
- [Quick Picks](#quick-picks)
- [⭐ Support This Project / 支持一下](#-support-this-project--支持一下)

---

### Android SMS Gateways & Forwarders

Turn a spare Android phone into a controllable SMS endpoint with your own SIM.

- **[pppscn/SmsForwarder](https://github.com/pppscn/SmsForwarder)** `Kotlin` ⭐ 29.6k — The most complete Chinese-ecosystem forwarder: watches SMS, calls and app notifications, then routes them by rule to DingTalk, WeCom, Feishu, email, Bark, webhook, Telegram and more.
- **[NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms)** `Go` ⭐ 7.3k — Send and receive SMS from your own Android phone through a simple HTTP API, end-to-end encrypted, with a web UI.
- **[capcom6/android-sms-gateway](https://github.com/capcom6/android-sms-gateway)** `Kotlin` ⭐ 6.1k — Android SMS Gateway app exposing local/cloud APIs for sending and receiving SMS, with webhook push.
- **[textbee/textbee](https://github.com/textbee/textbee)** `TypeScript` ⭐ 3.5k — Open-source SMS gateway turning an Android phone into a REST SMS API, with a web dashboard and self-hosting support.
- **[ushahidi/SMSSync](https://github.com/ushahidi/SMSSync)** `Java` ⭐ 1.2k — Android SMS gateway originally built for humanitarian data collection; forwards messages to an HTTP endpoint.
- **[bogkonstantin/android_income_sms_gateway_webhook](https://github.com/bogkonstantin/android_income_sms_gateway_webhook)** `Java` ⭐ 723 — Minimal "incoming SMS → POST to URL" forwarder.
- **[traccar/traccar-sms-gateway](https://github.com/traccar/traccar-sms-gateway)** `Kotlin` ⭐ 705 — Android SMS gateway from the Traccar GPS ecosystem.
- **[jinweijie/notify-me](https://github.com/jinweijie/notify-me)** `Kotlin` ⭐ 632 — Forwards SMS and incoming calls to Bark, email and webhooks.
- **[juancresc/SMSHub](https://github.com/juancresc/SMSHub)** `Kotlin` ⭐ 279 — Android gateway for sending/receiving SMS over an HTTP API, written in Kotlin.
- **[SMS2Email/SMS2Email](https://github.com/SMS2Email/SMS2Email)** `Kotlin` ⭐ 216 — Forwards incoming SMS to an SMTP mail server.
- **[android-sms-gateway/server](https://github.com/android-sms-gateway/server)** `Go` ⭐ 212 — Companion self-hosted server for android-sms-gateway, dispatching SMS jobs to devices.
- **[ajay1212122/sms-gateway-go-client](https://github.com/ajay1212122/sms-gateway-go-client)** `Go` ⭐ 164 — Go client for the Android SMS Gateway API.
- **[EnixCoda/SMS-Forward](https://github.com/EnixCoda/SMS-Forward)** `Java` ⭐ 114 — Forward text messages from and to your Android phone.
- **[Godles-lab/usb-modem-sms](https://github.com/Godles-lab/usb-modem-sms)** `Kotlin` ⭐ 100 — Use a Quectel LTE modem over Android USB-OTG to send/receive SMS via AT commands.
- **[teslor/sms-telebot](https://github.com/teslor/sms-telebot)** `Dart` ⭐ 87 — Forwards SMS, calls, push notifications and battery alerts to Telegram, ntfy or email.

### Hardware & Modem Gateways

For USB modems, cellular modules, SIM/eSIM gateways and portable WiFi hardware.

- **[chenxuuu/sms_forwarding](https://github.com/chenxuuu/sms_forwarding)** ⭐ 1.7k — Low-cost hardware SMS forwarder with eSIM management, built on ML307 + ESP32-C3.
- **[MengMengCode/VoCat](https://github.com/MengMengCode/VoCat)** `Go` ⭐ 1.5k — Open-source web control panel and engineering toolkit for Quectel EC20/EC25-class cellular modules, including SMS.
- **[MddIdd/mdd-sim-gateway](https://github.com/MddIdd/mdd-sim-gateway)** `Python` ⭐ 739 — Self-hosted SIM/eSIM gateway for VoWiFi calling, SMS, cellular data and isolated regional egress.
- **[gammu/gammu](https://github.com/gammu/gammu)** `C` ⭐ 603 — Classic mobile-device management suite; `gammu-smsd` is the foundation of many self-built gateways.
- **[faucamp/python-gsmmodem](https://github.com/faucamp/python-gsmmodem)** `Python` ⭐ 396 — Control an attached GSM modem over serial: send/receive SMS, handle calls.
- **[dushixiang/uart_sms_forwarder](https://github.com/dushixiang/uart_sms_forwarder)** ⭐ 391 — UART SMS forwarder for Air780 cellular modules.
- **[pentagridsec/smsgate](https://github.com/pentagridsec/smsgate)** `Python` ⭐ 235 — Python server for sending and especially **receiving** SMS across multiple GSM modems.
- **[pagecat/vowifi_gateway](https://github.com/pagecat/vowifi_gateway)** `Python` ⭐ 215 — VoWiFi → SIP gateway with full SMS/phone support; needs only a Linux server and a PC/SC card reader.
- **[pajikos/sms-gammu-gateway](https://github.com/pajikos/sms-gammu-gateway)** `Python` ⭐ 177 — Simple SMS REST API gateway for Gammu-supported devices.
- **[adammck/pygsm](https://github.com/adammck/pygsm)** `Python` ⭐ 136 — Lightweight Python library to send and receive SMS via a GSM modem.
- **[cyfrit/sms_forwarder](https://github.com/cyfrit/sms_forwarder)** `Python` ⭐ 110 — Low-cost SMS forwarder based on portable WiFi hardware.
- **[lkiuyu/DbusSmsForwardCPlus](https://github.com/lkiuyu/DbusSmsForwardCPlus)** `C++` ⭐ 98 — C++ DBus SMS forwarder for portable WiFi devices flashed with Debian/OpenWrt.
- **[lkiuyu/DbusSmsForward](https://github.com/lkiuyu/DbusSmsForward)** `C#` ⭐ 74 — C# counterpart, forwarding new SMS to email by listening on DBus.
- **[Domochip/sms2mqtt](https://github.com/Domochip/sms2mqtt)** `Python` ⭐ 67 — Send/receive SMS over MQTT using a USB GSM dongle and Gammu; handy for Home Assistant.
- **[gammu/python-gammu](https://github.com/gammu/python-gammu)** ⭐ 62 — Official Python bindings for Gammu.
- **[kutovoys/sms-to-telegram](https://github.com/kutovoys/sms-to-telegram)** `Shell` ⭐ 61 — Docker container forwarding GSM-modem SMS to a Telegram chat using `gammu-smsd`.
- **[lvasiliev/smstools-http-api](https://github.com/lvasiliev/smstools-http-api)** `Python` ⭐ 23 — Adds an HTTP API to smstools3.
- **[Ti-webdev/docker-smstools3](https://github.com/Ti-webdev/docker-smstools3)** ⭐ 12 — Docker image for SMS Server Tools 3.

### Server-side Gateways & SMPP

Gateway servers, routing layers and protocol implementations for self-hosted infrastructure.

- **[typpo/textbelt](https://github.com/typpo/textbelt)** `JavaScript` ⭐ 3.4k — Open-source free SMS-sending API that can also be self-hosted.
- **[haxpax/gosms](https://github.com/haxpax/gosms)** `Go` ⭐ 1.5k — Your own local SMS gateway in Go.
- **[jookies/jasmin](https://github.com/jookies/jasmin)** `Python` ⭐ 1.2k — Open-source SMS gateway with SMPP/HTTP/REST support and a management CLI.
- **[playsms/playsms](https://github.com/playsms/playsms)** `PHP` ⭐ 898 — Web interface for SMS gateways and bulk SMS services.
- **[farhadi/node-smpp](https://github.com/farhadi/node-smpp)** `JavaScript` ⭐ 434 — SMPP client and server implementation in Node.js.
- **[daslearning-org/OpenSMS](https://github.com/daslearning-org/OpenSMS)** `Python` ⭐ 402 — Open-source locally hosted SMS API server.
- **[twitter-archive/cloudhopper-smpp](https://github.com/twitter-archive/cloudhopper-smpp)** `Java` ⭐ 385 — Efficient, scalable Java implementation of SMPP, open-sourced by Twitter.
- **[tzsk/sms](https://github.com/tzsk/sms)** `PHP` ⭐ 320 — Laravel multi-gateway SMS integration package.
- **[stefanfoulis/django-sendsms](https://github.com/stefanfoulis/django-sendsms)** `Python` ⭐ 265 — SMS sending API modeled after Django's email API.
- **[opentelecoms-org/jsmpp](https://github.com/opentelecoms-org/jsmpp)** `Java` ⭐ 263 — SMPP implemented in Java.
- **[fiorix/go-smpp](https://github.com/fiorix/go-smpp)** `Go` ⭐ 259 — SMPP 3.4 protocol for Go.
- **[linxGnu/gosmpp](https://github.com/linxGnu/gosmpp)** `Go` ⭐ 199 — SMPP 3.4 client library for Go.
- **[python-smpplib/python-smpplib](https://github.com/python-smpplib/python-smpplib)** `Python` ⭐ 193 — SMPP library for Python.
- **[pruiz/kannel](https://github.com/pruiz/kannel)** `C` ⭐ 43 — GitHub mirror of the classic Kannel SMS/WAP gateway ([official site](https://www.kannel.org/)).
- **[Sutto/whitepicketfence](https://github.com/Sutto/whitepicketfence)** `Ruby` ⭐ 5 — Historic micro SMS gateway built on rubygsm and Sinatra; useful as a reference.

### OTP Verification & Code Parsing

Libraries and services for building legitimate OTP flows in your own app, and for parsing codes on your own device.

- **[pyauth/pyotp](https://github.com/pyauth/pyotp)** `Python` ⭐ 3.4k — Python One-Time Password library (HOTP/TOTP).
- **[yeojz/otplib](https://github.com/yeojz/otplib)** `TypeScript` ⭐ 2.3k — OTP/2FA for Node.js and browsers; HOTP, TOTP and Google Authenticator compatible.
- **[tianma8023/XposedSmsCode](https://github.com/tianma8023/XposedSmsCode)** `Java` ⭐ 1.1k — Xposed module that recognizes verification codes in local SMS and copies them to the clipboard.
- **[Vonage/vonage-php-sdk-core](https://github.com/Vonage/vonage-php-sdk-core)** `PHP` ⭐ 930 — Official PHP client covering SMS, Voice, Verify (2FA) and more.
- **[stfalcon-studio/SmsVerifyCatcher](https://github.com/stfalcon-studio/SmsVerifyCatcher)** `Java` ⭐ 849 — Android library that automatically captures a verification code for in-app phone verification.
- **[knadh/otpgateway](https://github.com/knadh/otpgateway)** `Go` ⭐ 560 — Standalone server for address/OTP verification flows with pluggable providers (email, SMS, bank-penny).
- **[Vonage/vonage-node-sdk](https://github.com/Vonage/vonage-node-sdk)** `TypeScript` ⭐ 400 — Official Node.js client with Verify 2FA support.
- **[faizalshap/react-native-otp-verify](https://github.com/faizalshap/react-native-otp-verify)** ⭐ 293 — React Native SMS verification without extra permissions (SMS Retriever API).
- **[CuriousLearner/django-phone-verify](https://github.com/CuriousLearner/django-phone-verify)** `Python` ⭐ 292 — Django app for phone verification via security codes / OTP.
- **[Vonage/vonage-ruby-sdk](https://github.com/Vonage/vonage-ruby-sdk)** `Ruby` ⭐ 221 — Official Ruby client with Verify 2FA support.
- **[Vonage/vonage-python-sdk](https://github.com/Vonage/vonage-python-sdk)** `Python` ⭐ 218 — Official Python client with Verify 2FA support.
- **[worksome/verify-by-phone](https://github.com/worksome/verify-by-phone)** `PHP` ⭐ 147 — Laravel package for verifying a user via call or SMS.

### Testing & Mock Tools

Read verification codes in automated tests without touching real user numbers.

- **[mailslurp/mailslurp-client](https://github.com/mailslurp/mailslurp-client)** `TypeScript` ⭐ 51 — Official client for creating test inboxes/phone numbers and reading verification messages.
- **[NoriSte/cypress-otp](https://github.com/NoriSte/cypress-otp)** `JavaScript` ⭐ 48 — Enter a valid OTP token in your UI tests.
- **[mailslurp/examples](https://github.com/mailslurp/examples)** ⭐ 37 — Email testing and SMS verification examples across many frameworks.
- **[JastinXyz/fana](https://github.com/JastinXyz/fana)** `TypeScript` ⭐ 22 — Self-hostable disposable email with an API your tests can use: private inboxes, wait-for-mail, OTP extraction.
- **[mailslurp/cypress-mailslurp](https://github.com/mailslurp/cypress-mailslurp)** ⭐ 14 — Official Cypress plugin for reading verification codes in E2E tests.
- **[mailslurp/mailslurp-client-python](https://github.com/mailslurp/mailslurp-client-python)** `Python` ⭐ 8 — Official Python package for the MailSlurp email and SMS API.
- **[Twilio Test Credentials](https://www.twilio.com/docs/iam/test-credentials)** — Official docs: magic test numbers and credentials that never send a real SMS.
- **[Android SMS Retriever API](https://developers.google.com/identity/sms-retriever)** — Official docs: the compliant way to auto-read an OTP inside your own Android app, without SMS permissions.

### Lists & References

- **[mfitzp/List_of_SMS_gateways](https://github.com/mfitzp/List_of_SMS_gateways)** ⭐ 205 — List of SMS gateways migrated from Wikipedia.
- **[cubiclesoft/email_sms_mms_gateways](https://github.com/cubiclesoft/email_sms_mms_gateways)** ⭐ 199 — Known email-to-SMS/MMS/RCS carrier gateways in JSON form.
- **[parken/awesome-msgque](https://github.com/parken/awesome-msgque)** ⭐ 8 — Curated list of SMS community projects.
- **[jy02140251/awesome-sms-apis](https://github.com/jy02140251/awesome-sms-apis)** ⭐ 2 — Curated list of SMS API providers.
- **[Kannel](https://www.kannel.org/)** — Official site of the classic open-source SMS/WAP gateway.
- **[SMS Server Tools 3](https://smstools3.kekekasvi.com/)** — Official site of the long-running open-source SMS gateway daemon.

### Quick Picks

| If you want to… | Start with |
| --- | --- |
| Forward SMS from a spare Android phone to webhooks / chat | `pppscn/SmsForwarder`, `capcom6/android-sms-gateway` |
| Expose a REST API for sending & receiving SMS | `textbee/textbee`, `NdoleStudio/httpsms`, `daslearning-org/OpenSMS` |
| Build a gateway on a USB modem / cellular module | `gammu/gammu`, `pentagridsec/smsgate`, `MengMengCode/VoCat` |
| Assemble a low-cost hardware forwarder | `chenxuuu/sms_forwarding`, `dushixiang/uart_sms_forwarder` |
| Run a real SMS gateway / SMPP routing layer | `jookies/jasmin`, `playsms/playsms`, `farhadi/node-smpp` |
| Add OTP / 2FA to your own application | `knadh/otpgateway`, `pyauth/pyotp`, `yeojz/otplib`, Vonage SDKs |
| Read verification codes in E2E tests | `mailslurp/examples`, `NoriSte/cypress-otp`, Twilio Test Credentials |

---

<a name="简体中文"></a>

## 简体中文

一份精心整理的**自建短信网关、短信转发与验证码（OTP）开发工具**开源清单，只收录拥有公开源码的仓库。

> Star 数量为 2026 年 12 月采集的近似值，会随时间变化，请以 GitHub 为准。

### 为什么有这个仓库

开发或测试时想收一条验证码，去商业「接码平台」租号码既不可控也不合规。更稳妥的做法是：**用自己闲置的手机、SIM 卡或模组搭一个小网关** —— 自建、可审计、可对接自动化流程。

但相关项目散落在 GitHub 各个语种与社区里：中文圈、英文圈、硬件圈几乎互不重叠。这份清单按场景把它们聚到一起，同时明确划出不收录的范围。

### 收录范围与合规边界

| | 收录 ✅ | 不收录 ❌ |
| --- | --- | --- |
| 号码来源 | 自有设备、自有 SIM/eSIM、自有模组 | 商业接码 / 租号平台、第三方号码池 |
| 用途 | 自建网关、App 内 OTP、E2E 测试、协议研究 | 绕过实名注册、批量注册账号、绕过验证 |
| 工具类型 | 转发器、OTP 库、SMPP 协议栈、测试 Mock | 短信轰炸、骚扰工具、短信伪造、欺诈工具 |

> 本清单仅作索引与学习参考，收录不代表背书。使用前请自行核实项目的许可证、安全性与合规性，并遵守所在地法律法规、运营商规定与平台服务条款（含手机号实名制与反电信网络诈骗相关要求）。**请仅使用你本人所有或已获明确授权的号码与测试环境。**

### 目录

- [Android 短信网关与转发](#android-短信网关与转发)
- [硬件与模组网关](#硬件与模组网关)
- [服务端网关与 SMPP 协议](#服务端网关与-smpp-协议)
- [OTP 验证与验证码解析](#otp-验证与验证码解析)
- [测试与 Mock 工具](#测试与-mock-工具)
- [清单与资料](#清单与资料)
- [快速选型](#快速选型)
- [⭐ 支持一下](#-support-this-project--支持一下)

---

### Android 短信网关与转发

把闲置 Android 手机 + 自有 SIM 卡变成可控的短信端点。

- **[pppscn/SmsForwarder](https://github.com/pppscn/SmsForwarder)** `Kotlin` ⭐ 29.6k — 中文生态最完整的短信转发器：监控短信、来电、App 通知，按规则转发到钉钉、企业微信、飞书、邮箱、Bark、Webhook、Telegram 等。
- **[NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms)** `Go` ⭐ 7.3k — 用自有 Android 手机通过简洁的 HTTP API 收发短信，端到端加密，自带 Web 界面。
- **[capcom6/android-sms-gateway](https://github.com/capcom6/android-sms-gateway)** `Kotlin` ⭐ 6.1k — Android 短信网关 App，提供本地 / 云端 API 收发短信，支持 Webhook 推送。
- **[textbee/textbee](https://github.com/textbee/textbee)** `TypeScript` ⭐ 3.5k — 把 Android 手机变成 REST SMS API，带 Web 控制台，适合自托管。
- **[ushahidi/SMSSync](https://github.com/ushahidi/SMSSync)** `Java` ⭐ 1.2k — 源自公益数据采集场景的 Android 短信网关，转发到指定 HTTP 端点。
- **[bogkonstantin/android_income_sms_gateway_webhook](https://github.com/bogkonstantin/android_income_sms_gateway_webhook)** `Java` ⭐ 723 — 极简的「收到短信 → POST 到 URL」转发器。
- **[traccar/traccar-sms-gateway](https://github.com/traccar/traccar-sms-gateway)** `Kotlin` ⭐ 705 — Traccar GPS 生态的 Android 短信网关。
- **[jinweijie/notify-me](https://github.com/jinweijie/notify-me)** `Kotlin` ⭐ 632 — 收到短信 / 来电后转发到 Bark、Email、Webhook。
- **[juancresc/SMSHub](https://github.com/juancresc/SMSHub)** `Kotlin` ⭐ 279 — 通过 HTTP API 收发短信的 Android 网关（Kotlin）。
- **[SMS2Email/SMS2Email](https://github.com/SMS2Email/SMS2Email)** `Kotlin` ⭐ 216 — 把短信转发到 SMTP 邮件服务器。
- **[android-sms-gateway/server](https://github.com/android-sms-gateway/server)** `Go` ⭐ 212 — android-sms-gateway 的配套自托管服务端，负责向设备下发短信任务。
- **[ajay1212122/sms-gateway-go-client](https://github.com/ajay1212122/sms-gateway-go-client)** `Go` ⭐ 164 — Android SMS Gateway API 的 Go 客户端库。
- **[EnixCoda/SMS-Forward](https://github.com/EnixCoda/SMS-Forward)** `Java` ⭐ 114 — 双向转发 Android 短信。
- **[Godles-lab/usb-modem-sms](https://github.com/Godles-lab/usb-modem-sms)** `Kotlin` ⭐ 100 — Android 通过 USB-OTG 外接 Quectel 4G 模组，用 AT 指令收发短信。
- **[teslor/sms-telebot](https://github.com/teslor/sms-telebot)** `Dart` ⭐ 87 — 自动转发短信、来电、推送与电量提醒到 Telegram / ntfy / 邮件。

### 硬件与模组网关

面向 USB 模组、蜂窝模块、SIM/eSIM 网关与随身 WiFi 硬件。

- **[chenxuuu/sms_forwarding](https://github.com/chenxuuu/sms_forwarding)** ⭐ 1.7k — 低成本硬件短信转发器，支持 eSIM 管理，ML307 + ESP32-C3 方案。
- **[MengMengCode/VoCat](https://github.com/MengMengCode/VoCat)** `Go` ⭐ 1.5k — Quectel EC20/EC25 系列蜂窝模组的开源 Web 控制面板与工程工具箱（含短信）。
- **[MddIdd/mdd-sim-gateway](https://github.com/MddIdd/mdd-sim-gateway)** `Python` ⭐ 739 — 自托管 SIM/eSIM 网关：VoWiFi 通话、短信、蜂窝数据与区域出口隔离。
- **[gammu/gammu](https://github.com/gammu/gammu)** `C` ⭐ 603 — 经典的手机 / 模组管理工具集，`gammu-smsd` 是大量自建网关的底座。
- **[faucamp/python-gsmmodem](https://github.com/faucamp/python-gsmmodem)** `Python` ⭐ 396 — 通过串口控制 GSM 模组收发短信、处理来电。
- **[dushixiang/uart_sms_forwarder](https://github.com/dushixiang/uart_sms_forwarder)** ⭐ 391 — 合宙 Air780 模组的 UART 短信转发器。
- **[pentagridsec/smsgate](https://github.com/pentagridsec/smsgate)** `Python` ⭐ 235 — 多 GSM 模组收发短信的 Python 服务器，尤其擅长**接收**侧。
- **[pagecat/vowifi_gateway](https://github.com/pagecat/vowifi_gateway)** `Python` ⭐ 215 — VoWiFi → SIP 网关，完整支持短信与通话，只需 Linux 服务器 + PC/SC 读卡器。
- **[pajikos/sms-gammu-gateway](https://github.com/pajikos/sms-gammu-gateway)** `Python` ⭐ 177 — 基于 Gammu 设备的极简 SMS REST API 网关。
- **[adammck/pygsm](https://github.com/adammck/pygsm)** `Python` ⭐ 136 — 通过 GSM 模组收发短信的轻量 Python 库。
- **[cyfrit/sms_forwarder](https://github.com/cyfrit/sms_forwarder)** `Python` ⭐ 110 — 基于便携 WiFi 设备的低成本短信转发。
- **[lkiuyu/DbusSmsForwardCPlus](https://github.com/lkiuyu/DbusSmsForwardCPlus)** `C++` ⭐ 98 — 随身 WiFi 刷 Debian/OpenWrt 后监听 DBus 转发短信（C++ 版）。
- **[lkiuyu/DbusSmsForward](https://github.com/lkiuyu/DbusSmsForward)** `C#` ⭐ 74 — 同系列 C# 版，通过 DBus 实时获取新短信并转发到邮箱。
- **[Domochip/sms2mqtt](https://github.com/Domochip/sms2mqtt)** `Python` ⭐ 67 — USB GSM 棒 + Gammu → MQTT 收发短信，适合接入 Home Assistant。
- **[gammu/python-gammu](https://github.com/gammu/python-gammu)** ⭐ 62 — Gammu 官方 Python 绑定。
- **[kutovoys/sms-to-telegram](https://github.com/kutovoys/sms-to-telegram)** `Shell` ⭐ 61 — Docker 容器，用 `gammu-smsd` 把 GSM 模组短信转发到 Telegram。
- **[lvasiliev/smstools-http-api](https://github.com/lvasiliev/smstools-http-api)** `Python` ⭐ 23 — 为 smstools3 增加 HTTP API。
- **[Ti-webdev/docker-smstools3](https://github.com/Ti-webdev/docker-smstools3)** ⭐ 12 — SMS Server Tools 3 的 Docker 镜像。

### 服务端网关与 SMPP 协议

网关服务、路由层与协议实现，适合自建基础设施。

- **[typpo/textbelt](https://github.com/typpo/textbelt)** `JavaScript` ⭐ 3.4k — 开源免费发短信 API，也可自托管。
- **[haxpax/gosms](https://github.com/haxpax/gosms)** `Go` ⭐ 1.5k — Go 写的本地 SMS 网关。
- **[jookies/jasmin](https://github.com/jookies/jasmin)** `Python` ⭐ 1.2k — 开源 SMS 网关，支持 SMPP / HTTP / REST，带管理 CLI。
- **[playsms/playsms](https://github.com/playsms/playsms)** `PHP` ⭐ 898 — SMS 网关与群发服务的 Web 管理界面。
- **[farhadi/node-smpp](https://github.com/farhadi/node-smpp)** `JavaScript` ⭐ 434 — Node.js 的 SMPP 客户端 / 服务端实现。
- **[daslearning-org/OpenSMS](https://github.com/daslearning-org/OpenSMS)** `Python` ⭐ 402 — 本地自托管的 SMS API Server。
- **[twitter-archive/cloudhopper-smpp](https://github.com/twitter-archive/cloudhopper-smpp)** `Java` ⭐ 385 — Twitter 开源的高效可扩展 Java SMPP 实现。
- **[tzsk/sms](https://github.com/tzsk/sms)** `PHP` ⭐ 320 — Laravel 多网关短信集成包。
- **[stefanfoulis/django-sendsms](https://github.com/stefanfoulis/django-sendsms)** `Python` ⭐ 265 — 仿 Django email API 设计的短信发送后端。
- **[opentelecoms-org/jsmpp](https://github.com/opentelecoms-org/jsmpp)** `Java` ⭐ 263 — Java 版 SMPP 协议实现。
- **[fiorix/go-smpp](https://github.com/fiorix/go-smpp)** `Go` ⭐ 259 — Go 的 SMPP 3.4 协议库。
- **[linxGnu/gosmpp](https://github.com/linxGnu/gosmpp)** `Go` ⭐ 199 — Go 的 SMPP 3.4 客户端库。
- **[python-smpplib/python-smpplib](https://github.com/python-smpplib/python-smpplib)** `Python` ⭐ 193 — Python SMPP 库。
- **[pruiz/kannel](https://github.com/pruiz/kannel)** `C` ⭐ 43 — 经典 Kannel SMS/WAP 网关的 GitHub 镜像（[官网](https://www.kannel.org/)）。
- **[Sutto/whitepicketfence](https://github.com/Sutto/whitepicketfence)** `Ruby` ⭐ 5 — 基于 rubygsm + Sinatra 的微型 Web 短信网关，历史项目，可作参考。

### OTP 验证与验证码解析

用于在自己的 App 里实现合规 OTP 流程，以及在本机解析验证码。

- **[pyauth/pyotp](https://github.com/pyauth/pyotp)** `Python` ⭐ 3.4k — Python 一次性密码库（HOTP / TOTP）。
- **[yeojz/otplib](https://github.com/yeojz/otplib)** `TypeScript` ⭐ 2.3k — Node.js / 浏览器 OTP 2FA 库，支持 HOTP、TOTP 与 Google Authenticator。
- **[tianma8023/XposedSmsCode](https://github.com/tianma8023/XposedSmsCode)** `Java` ⭐ 1.1k — Xposed 模块，识别本机短信中的验证码并复制到剪贴板。
- **[Vonage/vonage-php-sdk-core](https://github.com/Vonage/vonage-php-sdk-core)** `PHP` ⭐ 930 — Vonage 官方 PHP SDK，覆盖 SMS、Voice、Verify 2FA 等。
- **[stfalcon-studio/SmsVerifyCatcher](https://github.com/stfalcon-studio/SmsVerifyCatcher)** `Java` ⭐ 849 — Android 库，App 内自动捕获验证码完成手机号验证。
- **[knadh/otpgateway](https://github.com/knadh/otpgateway)** `Go` ⭐ 560 — 独立的地址与 OTP 验证服务，provider 可插拔（邮件 / 短信 / 银行小额打款）。
- **[Vonage/vonage-node-sdk](https://github.com/Vonage/vonage-node-sdk)** `TypeScript` ⭐ 400 — 官方 Node.js SDK，含 Verify 2FA。
- **[faizalshap/react-native-otp-verify](https://github.com/faizalshap/react-native-otp-verify)** ⭐ 293 — React Native 无额外权限的短信验证（SMS Retriever API）。
- **[CuriousLearner/django-phone-verify](https://github.com/CuriousLearner/django-phone-verify)** `Python` ⭐ 292 — Django 手机号 / OTP 验证应用。
- **[Vonage/vonage-ruby-sdk](https://github.com/Vonage/vonage-ruby-sdk)** `Ruby` ⭐ 221 — 官方 Ruby SDK，含 Verify 2FA。
- **[Vonage/vonage-python-sdk](https://github.com/Vonage/vonage-python-sdk)** `Python` ⭐ 218 — 官方 Python SDK，含 Verify 2FA。
- **[worksome/verify-by-phone](https://github.com/worksome/verify-by-phone)** `PHP` ⭐ 147 — Laravel 通过电话或短信验证用户的扩展包。

### 测试与 Mock 工具

在自动化测试里读取验证码，不触碰真实用户号码。

- **[mailslurp/mailslurp-client](https://github.com/mailslurp/mailslurp-client)** `TypeScript` ⭐ 51 — 官方客户端，可创建测试收件箱 / 测试号码并读取验证消息。
- **[NoriSte/cypress-otp](https://github.com/NoriSte/cypress-otp)** `JavaScript` ⭐ 48 — 在 UI 测试里填入有效的 OTP。
- **[mailslurp/examples](https://github.com/mailslurp/examples)** ⭐ 37 — 各主流框架下邮箱测试与短信验证的示例集。
- **[JastinXyz/fana](https://github.com/JastinXyz/fana)** `TypeScript` ⭐ 22 — 自托管一次性邮箱 + API，支持等待邮件、OTP 提取（邮件侧测试）。
- **[mailslurp/cypress-mailslurp](https://github.com/mailslurp/cypress-mailslurp)** ⭐ 14 — 官方 Cypress 插件，在 E2E 测试里读取验证码。
- **[mailslurp/mailslurp-client-python](https://github.com/mailslurp/mailslurp-client-python)** `Python` ⭐ 8 — MailSlurp 官方 Python 包。
- **[Twilio Test Credentials](https://www.twilio.com/docs/iam/test-credentials)** — 官方文档：魔法测试号码与测试凭据，不会真实发送短信。
- **[Android SMS Retriever API](https://developers.google.com/identity/sms-retriever)** — 官方文档：在自己的 Android App 内合规自动读取验证码，无需短信权限。

### 清单与资料

- **[mfitzp/List_of_SMS_gateways](https://github.com/mfitzp/List_of_SMS_gateways)** ⭐ 205 — 从维基百科迁移保存的 SMS 网关清单。
- **[cubiclesoft/email_sms_mms_gateways](https://github.com/cubiclesoft/email_sms_mms_gateways)** ⭐ 199 — 已知运营商 email → SMS/MMS/RCS 网关的 JSON 数据。
- **[parken/awesome-msgque](https://github.com/parken/awesome-msgque)** ⭐ 8 — SMS 社区项目精选清单。
- **[jy02140251/awesome-sms-apis](https://github.com/jy02140251/awesome-sms-apis)** ⭐ 2 — SMS API 服务商清单。
- **[Kannel 官网](https://www.kannel.org/)** — 经典开源 SMS/WAP 网关。
- **[SMS Server Tools 3 官网](https://smstools3.kekekasvi.com/)** — 长青的开源短信网关守护进程。

### 快速选型

| 想做什么 | 优先看 |
| --- | --- |
| 把闲置 Android 手机的短信转发到 Webhook / 群聊 | `pppscn/SmsForwarder`、`capcom6/android-sms-gateway` |
| 暴露收发短信的 REST API | `textbee/textbee`、`NdoleStudio/httpsms`、`daslearning-org/OpenSMS` |
| 用 USB 模组 / 蜂窝模块搭网关 | `gammu/gammu`、`pentagridsec/smsgate`、`MengMengCode/VoCat` |
| 做低成本硬件转发器 | `chenxuuu/sms_forwarding`、`dushixiang/uart_sms_forwarder` |
| 跑真正的短信网关 / SMPP 路由层 | `jookies/jasmin`、`playsms/playsms`、`farhadi/node-smpp` |
| 给自己的应用加 OTP / 2FA | `knadh/otpgateway`、`pyauth/pyotp`、`yeojz/otplib`、Vonage SDK |
| 在 E2E 测试里读验证码 | `mailslurp/examples`、`NoriSte/cypress-otp`、Twilio Test Credentials |

---

## ⭐ Support This Project / 支持一下

<p align="center">
  <b>这份清单完全免费、持续更新。如果它帮你节省了翻仓库的时间，点个 Star 就是最大的鼓励，请我喝杯咖啡则是对我更新的直接支持。🙌</b><br/>
  <i>This list is free and continuously updated. If it saved you time, a Star means the world — and a coffee directly fuels future updates.</i>
</p>

<p align="center">
  ⭐ <b>点个 Star</b>，让更多开发者发现它 —— 右上角那颗小星星，是我继续维护的动力。<br/>
  ⭐ <b>Star</b> it so more developers can find it — that little star in the top-right corner keeps me going.
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <b>微信支付 / WeChat Pay</b><br/>
      <img src="assets/wechat-pay.jpg" width="260" alt="微信收款码"/><br/>
      <sub>打开微信扫一扫</sub>
    </td>
    <td align="center" width="50%">
      <b>支付宝 / Alipay</b><br/>
      <img src="assets/alipay.jpg" width="260" alt="支付宝收款码"/><br/>
      <sub>打开支付宝扫一扫</sub>
    </td>
  </tr>
</table>

<p align="center">
  ☕ 感谢每一份支持 —— 每一笔打赏都会变成更多优质项目的整理与分享。<br/>
  ☕ Thanks for every bit of support — every coffee turns into more curated projects.
</p>

---

## Disclaimer / 免责声明

- 本清单仅作索引与学习参考，收录不代表背书；使用前请自行核实项目的许可证、安全性与合规性。
- Star 数量为采集时的近似值，会随时间变化。
- 请勿将本项目用于任何违反所在地法律法规、运营商规定或平台服务条款的用途。
- This list is for indexing and learning only. Inclusion does not imply endorsement. Verify each project's license, security and compliance before use, and comply with all applicable laws, carrier rules and platform terms.

## Contributing / 贡献

欢迎提交优质开源项目！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。  
Contributions are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md).

贡献者留名（感谢每一位让开源更美好的人 🙏）：

<a href="https://github.com/heartforestlab/awesome-sms-receive/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=heartforestlab/awesome-sms-receive" alt="contributors" />
</a>

## License / 许可证

[ MIT © heartforestlab ](LICENSE)

---

<div align="center">

<p><b>如果觉得有用，别忘了点个 ⭐ Star，让更多人看到！</b></p>

<p>Made with ❤️ by <a href="https://github.com/heartforestlab">heartforestlab</a></p>

</div>
