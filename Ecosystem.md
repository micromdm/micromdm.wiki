# MicroMDM Ecosystem

Links to orchestrators, integrations, and other tools and resources related to MicroMDM and open source MDM. These are not official MicroMDM projects; please direct inquiries towards the respective projects.

Also see [[Links]].

## MDM Orchestrators

Tools which facilitate the sending of MDM commands and coordinate responses.

* MDMDirector  
https://github.com/mdmdirector/mdmdirector
* https://github.com/tomaswallentinus/mdm
* MunkiMDM - Flask app for connecting Munki and MicroMDM for API calls based on Munki's manifests, conditionals, etc. Install MDM profiles or VPP apps  
https://github.com/munkimdm/munkimdm
* micromdm_munki - bash script to manage micromdm using munki.
https://github.com/islamadel/micromdm_munki
* DEPTool: This Django project provides a custom webapp interface to microMDM service  
https://github.com/trekkim/MDMTools - latest version
* [NanoCMD](https://github.com/micromdm/nanocmd): NanoCMD is a Go library and server for Apple MDM command workflows
* [Xavier](https://github.com/jefferyabbott/Xavier): Xavier is an open source project that provides a backend and frontend for open source MDM servers.
* [NanoHUB MDM Dashboard](https://github.com/kozistan/nanohub-mdm-dashboard): Web-based frontend and Flask backend for managing Apple devices.

## Integrations

Tools which integrate or coordinate with other management tools.

* mr-micromdm:  
https://github.com/joncrain/mr-micromdm

* dep-webview-oidc - A Go library and server for authenticating enrollments with an OpenID Connect provider. Also supports MicroMDM's dynamic SCEP challenges  
https://github.com/korylprince/dep-webview-oidc

## NanoMDM

NanoMDM projects — most of which can be used with either NanoMDM or MicroMDM

* [NanoMDM](https://github.com/micromdm/nanomdm) — NanoMDM is a minimalist Apple MDM server heavily inspired by MicroMDM
* [NanoDEP](https://github.com/micromdm/nanodep) — NanoDEP is a set of tools and a Go library powering them for communicating with Apple's Device Enrollment Program (DEP) API servers. Works with MicroMDM and NanoMDM (or any MDM server).
* [NanoCMD](https://github.com/micromdm/nanocmd) — NanoCMD is a Go library and server for Apple MDM command workflows. Works with MicroMDM and NanoMDM.
* [KMFDDM](https://github.com/jessepeterson/kmfddm) — KMFDDM is an Apple Declarative Device Management (DDM) server. It works together with NanoMDM. Works with MicroMDM and NanoMDM.

## Tools

* boltcopy (see [Tips & Tricks](https://github.com/micromdm/micromdm/wiki/Tips-&-Tricks))  
https://github.com/jessepeterson/boltcopy
* [mdmpasswd](https://github.com/jessepeterson/mdmpasswd): Apple MDM AccountConfiguration password generator
* MDS:  
https://twocanoes.com/products/mac/mac-deploy-stick/
* [nanohubctl](https://github.com/macadmins/nanohubctl): Helper binary for working with kmfddm endpoints
* [nanohub-cli](https://github.com/part1cleth1ef/nanohub-cli): Helper tool for interacting with NanoHUB

## Demo/Sandbox setups

* mdmsandbox (Note: For exploration, basic development only. Don't use in production)  
https://github.com/discentem/mdmsandbox
* nanomdmsandbox (see also [the MDOYVR22 talk](https://www.youtube.com/watch?v=yoFZXsCEvUc))  
https://github.com/discentem/nanomdmsandbox
* [ddm_infra](https://github.com/macadmins/ddm_infra): Example Repo for setting up a nanoMDM + kmfddm server.
  * [ddm_examples](https://github.com/macadmins/ddm_examples): Examples of DDM on macOS for use with kmfddm
* [nanostarter](https://github.com/sheshenia/nanostarter): UI helper tool for Nanomdm quickstart with SCEP server and Ngrok