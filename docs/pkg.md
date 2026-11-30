---
url: /pkg.md
---
# Package

> Packages collected by X-CMD, managed by the [env](/mod/env.md) module. For more information [get-started](/pkg/get-started.md)

## Packages

### AI & LLM

- [claude-code](/claude-code): Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.
- [opencode](/opencode): The open source AI coding agent.
- [gemini-cli](/gemini-cli): Gemini CLI is an official command-line tool from Google. Designed as an AI-powered assistant for developers, it connects to your local tools, understands your code, and helps streamline your workflow.
- [codex](/codex): OpenAI Codex CLI - Lightweight coding agent that runs in your terminal
- [agent-browser](/agent-browser): Headless browser automation CLI for AI agents. Fast Rust CLI with Node.js fallback.
- [aichat](/aichat): Use GPT-4(V), Gemini, LocalAI, Ollama and other LLMs in the terminal
- [catai](/catai): Chat UI and Local API for the Llama models
- [chatblade](/chatblade): Chatblade is a versatile command-line interface (CLI) tool designed to interact with OpenAI's ChatGPT.
- [gpt-engineer](/gpt-engineer): gpt-engineer is a commercial project that automatically generates web applications by interacting with AI through natural language
- [gptscript](/gptscript): a new scripting language to automate your interaction with a Large Language Model (LLM), namely OpenAI
- [gptui](/gptui): A GPT conversational TUI tool that runs within the terminal
- [how2](/how2): Use an external AI server to find the best unix command line suggestions
- [huggingface](/huggingface): Client library to download and publish models, datasets and other repos on the huggingface.co hub
- [llm](/llm): Access large language models from the command-line
- [open-interpreter](/open-interpreter): An open-source, locally running implementation of OpenAI's Code Interpreter
- [whispercpp](/whispercpp): Port of OpenAI's Whisper model in C/C++
- [chatgpt](/chatgpt): Command line interface for ChatGPT

### Build

- [just](/just): just is a handy way to save and run project-specific commands

### C++

- [cppman](/cppman): C++ 98/11/14/17/20 manual pages for Linux/MacOS

### Public cloud resources

- [awscli](/awscli): Universal Command Line Interface for Amazon Web Services
- [aliyun](/aliyun): The Alibaba Cloud CLI is a tool to manage and use Alibaba Cloud resources through a command line interface
- [azure-cli](/azure-cli): The Azure Command-Line Interface to connect to Azure and execute administrative commands on Azure resources
- [ibmcloud](/ibmcloud): This is the command line client for IBM Cloud
- [doctl](/doctl): The official command line interface for the DigitalOcean API
- [hcloud](/hcloud): A command-line interface for Hetzner Cloud
- [koocli](/koocli): HUAWEI cloud Command Line Tool provides a way to call cloud service APIs through the CLI
- [flarectl](/flarectl): A CLI application for interacting with a Cloudflare account
- [wrangler](/wrangler): the CLI for Cloudflare Workers
- [fastly](/fastly): fastly is an open-source command line tool for interacting with the Fastly API. Use it to create services, manage backends and domains, upload VCL or build and deploy Compute packages
- [ucloud](/ucloud): UCloud Command Line Interface
- [oci-cli](/oci-cli): Command Line Interface for Oracle Cloud Infrastructure
- [vultr-cli](/vultr-cli): Official command line tool for Vultr services
- [jdcloud_cli](/jdcloud_cli): jdcloud CLI
- [linode-cli](/linode-cli): The Linode Command Line Interface
- [qingcloud-cli](/qingcloud-cli): qingcloud-cli is a command-line interface for managing qingcloud resources
- [scw](/scw): Scaleway CLI is a tool to help you pilot your Scaleway infrastructure directly from your terminal
- [drive](/drive): Google Drive client for command line
- [influx](/influx): CLI for managing resources in InfluxDB v2
- [qshell](/qshell): Use the command-line tools of the Qiniu Cloud API service
- [create-cloudflare](/create-cloudflare): the CLI for Cloudflare Workers
- [heroku](/heroku): CLI to interact with Heroku
- [athenacli](/athenacli): AthenaCLI is a CLI tool for AWS Athena service that can do auto-completion and syntax highlighting

### Tools for cloud management

- [rclone](/rclone): A command-line tool for managing cloud storage files
- [cloudlist](/cloudlist): Cloudlist is a multi-cloud tool for getting Assets from Cloud Providers, maintaining a centralized list of assets across multiple clouds with very little configuration efforts
- [opentofu](/opentofu): OpenTofu lets you declaratively manage your cloud infrastructure
- [terraform](/terraform): Automate infrastructure on any cloud with Terraform
- [ansible](/ansible): Ansible is a radically simple IT automation platform that makes your applications and systems easier to deploy and maintain
- [pyinfra](/pyinfra): pyinfra automates/provisions/manages/deploys infrastructure

### Common

- [7za](/7za): 7za is an open-source file compression and decompression tool, which is a command-line version of 7-Zip
- [zstd](/zstd): An efficient file compression tool based on the ZStandard algorithm
- [ouch](/ouch): A CLI tool to compress and decompress various formats
- [busybox](/busybox): A streamlined tool set that integrates multiple commonly used commands and tools
- [dnote](/dnote): Dnote is a simple command line notebook for programmers
- [reviewdog](/reviewdog): Automated code review tool integrates with any code analysis tool

### Container

- [ctop](/ctop): Top-like interface for container metrics
- [dry](/dry): Dry is a terminal application to manage Docker and Docker Swarm
- [bwrap](/bwrap): bwrap is low-level unprivileged sandboxing tool used by Flatpak and similar projects
- [lazydocker](/lazydocker): A simple terminal UI for both docker and docker-compose
- [slim](/slim): Inspect, Minify and Debug Your Containers
- [syft](/syft): A CLI tool and Go library for generating a Software Bill of Materials (SBOM) from container images and filesystems.
- [lima](/lima): Lima launches Linux virtual machines with automatic file sharing and port forwarding (similar to WSL2)
- [dive](/dive): A tool for exploring a docker image, layer contents, and discovering ways to shrink the size of your Docker/OCI image.
- [hadolint](/hadolint): A smarter Dockerfile linter that helps you build best practice Docker images
- [copacetic](/copacetic): Buildkit-based CLI tool that can directly patch container images based on vulnerability scan results from popular tools such as Trivy
- [cosign](/cosign): Tools for code signing containers and binaries

### Kubernetes

- [helm](/helm): helm is the package manager for Kubernetes
- [minikube](/minikube): minikube is a tool for running single-node Kubernetes clusters on your local machine
- [kubectx](/kubectx): Tool that can switch between kubectl contexts easily and create aliases
- [kube-score](/kube-score): kube-score is a tool that performs static code analysis of your Kubernetes object definitions
- [kind](/kind): kind is a tool for running local Kubernetes clusters using Docker container "nodes"
- [kube-capacity](/kube-capacity): A simple CLI that provides an overview of the resource requests, limits, and utilization in a Kubernetes cluster
- [k3d](/k3d): k3d is a lightweight wrapper to run k3s (Rancher Lab’s minimal Kubernetes distribution) in docker
- [k9s](/k9s): K9s provides a terminal UI to interact with your Kubernetes clusters
- [kube-linter](/kube-linter): Static analysis tool for Kubernetes YAML files and Helm charts

### Binary Data

- [hexyl](/hexyl): A command-line hex viewer
- [upx](/upx): upx is an advanced executable file compressor
- [bed](/bed): Binary editor written in Go
- [fq](/fq): Tool, language and decoders for working with binary data.
- [protobuf](/protobuf): Protocol Buffers - Google's data interchange format

### CSV/TSV

- [xsv](/xsv): xsv is a command line program for indexing, slicing, analyzing, splitting and joining CSV files
- [csvkit](/csvkit): A suite of utilities for converting to and working with CSV ("The king of tabular file formats").
- [miller](/miller): Miller is a command-line tool for querying, shaping, and reformatting data files in various formats including CSV, TSV, JSON, and JSON Lines
- [trdsql](/trdsql): A CLI tool that can perform SQL queries on CSV, LTSV, JSON, and TBLN
- [csview](/csview): A high performance csv viewer with cjk/emoji support

### JSON/YML

- [jq](/jq): jq is a lightweight and flexible command-line JSON processor
- [yq](/yq): yq is a portable command-line YAML, JSON, XML, CSV, TOML and properties processor
- [gojq](/gojq): Pure Go implementation of jq
- [jqp](/jqp): a TUI playground for exploring jq
- [jless](/jless): jless is a command-line JSON viewer designed for reading, exploring, and searching through JSON data
- [fx](/fx): Terminal JSON viewer & processor
- [jc](/jc): Converts the output of common command-line tools, file types, and strings into JSON, YAML, or dictionaries
- [dasel](/dasel): Query and modification tools for JSON, YAML, TOML, XML, CSV data
- [gojo](/gojo): Yet another Go implementation of jo
- [hcl2json](/hcl2json): Convert hcl2 to json
- [gron](/gron): gron transforms JSON into discrete assignments to make it easier to `grep` for what you want and see the absolute 'path' to it. It eases the exploration of APIs that return large blobs of JSON but have terrible documentation
- [dyff](/dyff): A diff tool for YAML files, and sometimes JSON
- [ytt](/ytt): A YAML-structured template tool that helps you easily configure complex software with reusable templates and user-provided values

### Line Data

- [rg](/rg): rg is a line-oriented search tool that recursively searches the current directory for a regex pattern
- [fzf](/fzf): general-purpose command-line fuzzy finder
- [skim](/skim): A fuzzy finder for Rust
- [peco](/peco): Simplistic interactive filtering tool

### Text Data

- [xlsxsql](/xlsxsql): A CLI tool that executes SQL queries on various files including xlsx files and outputs the results to various files
- [sd](/sd): sd is an intuitive find & replace CLI
- [pandoc](/pandoc): An open-source document conversion tool that supports converting multiple document formats to each other, including Markdown, HTML, PDF, DOCX, and more

### General Database Tools

- [sqlfluff](/sqlfluff): A modular SQL linter and auto-formatter with support for multiple dialects and templated code.
- [migrate](/migrate): Database migrations written in Go,use as CLI or import as library
- [lazysql](/lazysql): A cross-platform TUI database management tool written in Go
- [usql](/usql): Universal command-line interface for SQL databases
- [gobackup](/gobackup): CLI tool for backup your databases, files to cloud storages in schedully.
- [mssql-cli](/mssql-cli): A command-line client for SQL Server with auto-completion and syntax highlighting
- [etcd](/etcd): etcd is a strongly consistent, distributed key-value store that provides a reliable way to store data that needs to be accessed by a distributed system or cluster of machines
- [harlequin](/harlequin): The SQL IDE for Your Terminal
- [influxdb](/influxdb): Scalable datastore for metrics, events, and real-time analytics

### MySQL Database

- [mycli](/mycli): MyCLI is a command line interface for MySQL, MariaDB, and Percona with auto-completion and syntax highlighting.

### SQLite Database

- [litecli](/litecli): CLI for SQLite Databases with auto-completion and syntax highlighting
- [ws4sqlite](/ws4sqlite): ws4sqlite is a server-side application that, applied to one or more SQLite files, allows to perform SQL queries and statements on them via REST (or better, JSON over HTTP)
- [sqlite3](/sqlite3): A lightweight embedded relational Database management system, cross platform support and easy to use
- [sqlean](/sqlean): sqlean is an extended collection of sqlite

### Editor

- [nvim](/nvim): Vim-fork focused on extensibility and usability
- [helix](/helix): A post-modern multimodal text editor that supports multi window editing
- [micro](/micro): A modern and intuitive terminal-based text editor
- [docsify-cli](/docsify-cli): Document generator, supports hot loading
- [sphinx](/sphinx): For creating smart and beautiful documents
- [obs](/obs): Interact with Obsidian in the terminal. Open, search, create, update, move and delete notes
- [ov](/ov): Feature-rich terminal text viewer

### Entertainment

- [shtris](/shtris): A Tetris game implemented by a shell
- [genact](/genact): A nonsense activity generator
- [anidbcli](/anidbcli): CLI for managing anime collection on local computer or NAS (using ssh only)

### File System

- [fd](/fd): A modern alternative for the `find` command, used for quickly searching files and directories in the file system
- [fselect](/fselect): Find files with SQL-like queries
- [bat](/bat): A `cat` clone with git integration and syntax highlighting support
- [zoxide](/zoxide): zoxide is a smarter cd command, inspired by z and autojump
- [difft](/difft): difft is a structural diff tool that compares files based on their syntax
- [diffoscope](/diffoscope): in-depth comparison of files, archives, and directories
- [unoconv](/unoconv): Universal Office Converter - Office document conversion
- [trash-cli](/trash-cli): trash-cli trashes files recording the original path, deletion date, and permissions
- [ncp](/ncp): Asynchronous recursive file copy utility.
- [chezmoi](/chezmoi): Manage your dotfiles across multiple diverse machines, securely
- [croc](/croc): a tool that allows any two computers to simply and securely transfer files and folders
- [ffsend](/ffsend): A feature-rich Firefox Send client that allows easy, secure, and encrypted sharing of files and directories from the command line via secure, private links
- [magika](/magika): A tool to determine the content type of a file with deep-learning

### Disk

- [duf](/duf): A modern alternative to the `df` command, used to view disk space usage and disk file system information
- [dust](/dust): A modern alternative to the `du` command, used to view disk space usage
- [diskusage](/diskusage): A tool for showing disk usage(Linux, MacOS and Windows), it is a very fast utility to find largest directories or files
- [ncdu](/ncdu): A disk usage analyzer with ncurses interface
- [godu](/godu): Simple golang utility helping to discover large files/folders
- [gdu](/gdu): Pretty fast disk usage analyzer written in Go
- [dua](/dua): a tool to conveniently learn about the usage of disk space of a given directory
- [smartctl](/smartctl): smartctl is a command-line suite or tool that implements SMART tasks under Unix-like systems

### File Manager

- [yazi](/yazi): Blazing Fast Terminal File Manager
- [superfile](/superfile): Pretty fancy and modern terminal file manager
- [lf](/lf): Terminal file manager
- [broot](/broot): `broot` is a terminal-based file manager that allows for quick locating and manipulation of files and directories. It enables sorting, filtering, and operations on files and directories based on various criteria
- [ranger](/ranger): Vim-like file manager
- [xplr](/xplr): A hackable, minimal, fast TUI file explorer
- [eza](/eza): A modern, maintained replacement for ls
- [exa](/exa): A modern alternative to the `ls` command, More distinctive and user-friendly
- [lsd](/lsd): This project is a rewrite of GNU ls with lots of added features like colors, icons, tree-view, more formatting options etc.
- [g](/g): A modern replacement for ls

### Infrastructure as Code

- [python-openstackclient](/python-openstackclient): OpenStackClient (aka OSC) is a command-line client for OpenStack

### Calendar & Notes

- [taskbook](/taskbook): Tasks, boards & notes for the command-line habitat
- [td-cli](/td-cli): A todo command line todo manager
- [gcalcli](/gcalcli): Google Calendar Command Line Interface
- [pueue](/pueue): Pueue is a command-line task management tool for sequential and parallel execution of long-running tasks
- [khal](/khal): A standards based terminal calendar

### Language

- [d2](/d2): Modern charting scripting language that converts text into charts
- [python](/python): The miniconda version of python is mainly suitable for scientific computing and data analysis, machine learning and deep learning, scientific research and experiments, etc.
- [zig](/zig): Zig is a general-purpose programming language and toolchain for maintaining robust, optimal and reusable software
- [go](/go): A statically strongly typed, compiled, and concurrent open source programming language developed by Google
- [java](/java): Java is a computer programming language. It has features such as cross-platform compatibility, object-oriented programming, and generic programming, and is widely used in web application development and mobile application development
- [mawk](/mawk): mawk is an interpreter for the AWK Programming Language
- [lua](/lua): Lua is a powerful, efficient, lightweight, embeddable scripting language
- [kotlin](/kotlin): Statically typed programming language for the JVM
- [scala](/scala): Scala, short for Scalable Language, is a multi-paradigm programming language
- [tinygo](/tinygo): Go compiler for small places
- [arturo](/arturo): arturo programming language
- [groovy](/groovy): Groovy is an object-oriented programming language that is suitable for the JVM platform
- [julia](/julia): Julia is a high-level, high-performance dynamic language for technical computing

### JavaScript/TypeScript

- [node](/node): Node.js is an open-source, cross-platform, asynchronous event-driven JavaScript runtime environment based on the V8 engine
- [deno](/deno): A modern runtime for JavaScript, TypeScript, and WebAssembly
- [bun](/bun): A fast all-in-one JavaScript runtime
- [tsx](/tsx): A CLI for running TypeScript and ESM seamlessly (tsx is a standalone binary designed to replace node)
- [pm2](/pm2): Node.js Production Process Manager with a built-in Load Balancer
- [ts-node](/ts-node): TypeScript execution and REPL for node.js
- [hint](/hint): A customizable linting tool that helps you improve your website's accessibility, speed, cross-browser compatibility, and more by checking your code for best practices and common errors

### Perl/Raku

- [perl](/perl): Perl is a general scripting language with powerful text processing and regular expression functions
- [raku](/raku): A general, progressive type of programming language that supports multiple programming paradigms

### Python

- [uv](/uv): An extremely fast Python package and project manager, written in Rust.
- [rye](/rye): A comprehensive Python project and package management solution.
- [miniconda](/miniconda): A streamlined version of Anaconda Distribution, featuring `conda`, `Python`, and a curated selection of packages, designed specifically for the fields of data science and machine learning.
- [norwegianblue](/norwegianblue): CLI to show end-of-life dates for a number of products. Such as Python, Ubuntu, Centos.
- [pygments](/pygments): Pygments is a generic syntax highlighter written in Python
- [copier](/copier): A library for rendering project templates
- [cookiecutter](/cookiecutter): A command-line utility that creates projects from project templates, e.g. creating a Python package project from a Python package project template.
- [bowler](/bowler): Safe code refactoring for modern Python projects
- [rebound-cli](/rebound-cli): Command-line tool that instantly fetches Stack Overflow results when an exception is thrown
- [invoke](/invoke): Pythonic task management & command execution
- [doit](/doit): task management & automation tool
- [pipx](/pipx): Install and Run Python Applications in Isolated Environments
- [pytype](/pytype): Python type inferencer
- [pylint](/pylint): python code static checker
- [monkeytype](/monkeytype): A Python library that generates static type annotations by collecting runtime types
- [black](/black): The uncompromising code formatter
- [isort](/isort): A Python utility / library to sort Python imports
- [prospector](/prospector): Prospector is a tool to analyse Python code by aggregating the result of other tools
- [pyre-check](/pyre-check): A performant type checker for Python
- [wemake-python-styleguide](/wemake-python-styleguide): The strictest and most opinionated python linter ever
- [vulture](/vulture): Find dead Python code
- [howdoi](/howdoi): A command-line tool and python library to find programming problems in the terminal
- [cruft](/cruft): Allows you to maintain all the necessary cruft for packaging and building projects separate from the code you intentionally write. Built on-top of CookieCutter.
- [face_recognition](/face_recognition): The command line tool of face_recognition is used to identify and advance face information in pictures.

### Linter

- [ruff](/ruff): An extremely fast Python linter and code formatter, written in Rust
- [yapf](/yapf): A formatter for Python code
- [dotenv-linter](/dotenv-linter): dotenv-linter can check / fix / compare .env files for problems that may cause the application to malfunction
- [sqlfmt](/sqlfmt): SQL formatting tool

### macOS

- [mackup](/mackup): Keep your application settings in sync (OS X/Linux)

### Markdown/HTML

- [comrak](/comrak): CommonMark + GFM compatible Markdown parser and renderer
- [decktape](/decktape): High-quality PDF exporter for HTML presentation frameworks
- [glow](/glow): glow is a terminal based markdown reader
- [mdtsql](/mdtsql): Execute SQL to markdown table and convert to other format
- [monolith](/monolith): CLI tool for saving complete web pages as a single HTML file
- [mystmd](/mystmd): MyST Markdown Tools
- [mdcat](/mdcat): cat for markdown
- [rumdl](/rumdl): Markdown Linter and Formatter written in Rust

### Multimedia

- [vhs](/vhs): Command line recording tool, used to record terminal operations into video files
- [doitlive](/doitlive): a tool for live presentations in the terminal
- [asciinema](/asciinema): asciinema is a suite of tools for recording, replaying, and sharing terminal sessions.
- [carbonyl](/carbonyl): Chromium-based terminal browser supports almost all Web APIs, including WebGL, WebGPU, audio and video playback, animation, etc.
- [ffmpeg](/ffmpeg): ffmpeg is a collection of libraries and tools for working with multimedia content such as audio, video, subtitles, and related metadata
- [agg](/agg): asciinema gif generator
- [magick](/magick): magick is used to display, convert, and edit raster and vector image files
- [pdfcpu](/pdfcpu): pdfcpu is a PDF processing library written in Go supporting encryption
- [pdfminer](/pdfminer): PDF parser and analyzer
- [termsvg](/termsvg): Record, share and export your terminal as a animated SVG image.
- [mermaid-cli](/mermaid-cli): The command line tool of the Mermaid library is used to generate various types of charts such as flow charts, sequence diagrams, and Gantt charts on the command line.
- [ascii-image-converter](/ascii-image-converter): A cross-platform command-line tool to convert images into ascii art and print them on the console
- [beets](/beets): music library manager and MusicBrainz tagger
- [nasa-cli](/nasa-cli): A CLI for NASA's Astronomy Picture of the Day
- [gallery-dl](/gallery-dl): Command-line program to download image galleries and collections from several image hosting sites
- [gifski](/gifski): GIF encoder based on libimagequant (pngquant)
- [ocrmypdf](/ocrmypdf): Open source tool for converting image text in PDF documents to searchable text (OCR)
- [editly](/editly): Editly is a tool and framework for declarative NLE (non-linear video editing) using Node.js and ffmpeg.Editly allows you to easily and programmatically create a video from a set of clips, images, audio and titles, with smooth transitions and music overlaid
- [video-to-ascii](/video-to-ascii): A simple python package for playing videos in the terminal using ASCII characters
- [icloudpd](/icloudpd): iCloud Photos Downloader
- [code2flow](/code2flow): Visualize your source code as DOT flowcharts
- [terminal-image-cli](/terminal-image-cli): Display images in the terminal

### Natural Language

- [fanyi](/fanyi): Chinese-English translation tool, powered by youDao/iciba/ChatGPT
- [pypinyin](/pypinyin): Convert Chinese characters to Pinyin
- [franc-cli](/franc-cli): CLI to detect the language of text
- [jieba](/jieba): Chinese Words Segmentation Utilities
- [deepl](/deepl): DeepL language translation command line tool

### Network

- [gping](/gping): Ping, but with a graph
- [tcping](/tcping): A tool to ping over a TCP connection.
- [globalping](/globalping): A simple CLI tool to run networking commands remotely from hundreds of globally distributed servers
- [nexttrace](/nexttrace): NextTrace, an open source visual route tracking CLI tool
- [nali](/nali): An offline tool for querying IP geographic information and CDN provider
- [trippy](/trippy): Trippy combines the functionality of traceroute and ping and is designed to assist with the analysis of networking issues
- [speedtest-cli](/speedtest-cli): Command line interface for testing internet bandwidth using speedtest.net
- [curl](/curl): A command line tool for transferring data with URL syntax
- [aria2](/aria2): An efficient compression algorithm and tool designed to provide fast compression and decompression speeds while maintaining a high compression ratio
- [tunasync](/tunasync): Mirror job management tool
- [curlie](/curlie): Curlie is a frontend to curl that adds the ease of use of httpie, without compromising on features and performance
- [t-get](/t-get): tget is wget for torrents
- [gost](/gost): A simple security tunnel written in Golang
- [mosquitto](/mosquitto): Message broker implementing the MQTT protocol
- [socat](/socat): A versatile web tool
- [traceroute](/traceroute): A network diagnostic tool used to track the path of data packets from the source host to the target host
- [websocat](/websocat): Netcat, curl and socat for WebSockets
- [doggo](/doggo): doggo is a modern command-line DNS client (like dig) written in Golang
- [magic-wormhole](/magic-wormhole): get things from one computer to another, safely
- [public-ip-cli](/public-ip-cli): Get your public IP address
- [frp](/frp): frp is a fast reverse proxy that allows you to expose a local server located behind a NAT or firewall to the Internet
- [termshark](/termshark): A terminal UI for tshark, inspired by Wireshark
- [xh](/xh): Friendly and fast tool for sending HTTP requests
- [brook](/brook): A cross-platform programmable network tool
- [certbot](/certbot): Certbot is EFF's tool to obtain certs from Let's Encrypt and (optionally) auto-enable HTTPS on your server.
- [grpcurl](/grpcurl): grpcurl is a command-line tool that lets you interact with gRPC servers
- [miniserve](/miniserve): A CLI tool to serve files and directories over HTTP
- [bore](/bore): A simple CLI tool for establishing a tunnel to localhost
- [benthos](/benthos): Benthos is a high performance and resilient stream processor
- [duckduckgo_search](/duckduckgo_search): Search for words, documents, images, news, maps and text translation using the DuckDuckGo.com search engine
- [ipatool](/ipatool): Command-line tool that allows searching and downloading app packages (known as ipa files) from the iOS App Store
- [chisel](/chisel): Fast TCP/UDP tunnel over HTTP
- [nico](/nico): A HTTP3 web server for reverse proxy and single page application
- [wetty](/wetty): WeTTY = Web + TTY. Terminal access in browser over http/https
- [tproxy](/tproxy): A cli tool for proxying and analyzing TCP connections
- [shodan](/shodan): Search engine for internet connected devices. Google lets you search for websites, and Shodan lets you search for devices.
- [zoomeye](/zoomeye): A cyberspace search engine that allows users to search for network devices using a browser
- [bandwhich](/bandwhich): a CLI utility for displaying current network utilization by process, connection and remote IP/hostname
- [json-server](/json-server): A json server that can quickly provide full fake REST API
- [localtunnel](/localtunnel): Expose localhost to the world
- [mitmproxy](/mitmproxy): mitmproxy is a free and open source interactive HTTPS proxy
- [mkcert](/mkcert): mkcert is a simple tool for making locally-trusted development certificates
- [serviceman](/serviceman): Cross-platform service management for Mac, Linux, and Windows
- [shadowsocks-rust](/shadowsocks-rust): shadowsocks is a fast tunnel proxy that helps you bypass firewalls
- [tun2brook](/tun2brook): The CLI version of Brook GUI
- [wuzz](/wuzz): An interactive cli tool for HTTP inspection
- [you-get](/you-get): You-Get is a tiny command-line utility to download media contents (videos, audios, images) from the Web

### OS Man.

- [procs](/procs): An alternative to the `ps` command, providing a concise and intuitive way to view and manage processes in the system
- [gotop](/gotop): Terminal based graphical interface monitor
- [glances](/glances): A cross-platform curses-based monitoring tool
- [bpytop](/bpytop): Resource monitor that shows usage and stats for processor, memory, disks, network and processes
- [bottom](/bottom): Customizable cross-platform graphical process/system monitor for terminals
- [zenith](/zenith): A system resource monitoring tool that monitors system resources such as CPU, memory, hard disk, network, etc
- [fkill-cli](/fkill-cli): Kill with interactive UI
- [joker](/joker): Joker can turn process into daemon
- [osquery](/osquery): osquery is a SQL powered operating system instrumentation, monitoring, and analytics framework
- [fastfetch](/fastfetch): An actively maintained, feature-rich and performance oriented, neofetch like system information tool.
- [macchina](/macchina): Fast, minimal and customizable system information frontend
- [ismc](/ismc): an Apple System Management Controller (SMC) CLI tool can decode and display temperature, fans, battery, power, voltage and current information
- [viddy](/viddy): Modern watch command
- [sampler](/sampler): A tool for shell commands execution, visualization and alerting
- [iamlive](/iamlive): Generate an IAM policy from AWS, Azure, or Google Cloud (GCP) calls using client-side monitoring (CSM) or embedded proxy
- [mirrord](/mirrord): Connect your local process and your cloud environment, and run local code in cloud conditions
- [nfpm](/nfpm): a simple deb, rpm, apk and arch linux packager written in Go

### PKG Manager

- [luarocks](/luarocks): A package manager for Lua modules

### Programming

- [tokei](/tokei): Tokei is a line count tool written in Rust
- [scc](/scc): A very fast, accurate code counter

### Reader

- [delta](/delta): Syntax highlighting pager for git, diff and grep output
- [haxor-news](/haxor-news): View and filter Hacker News from the command line: Posts, comments, and linked web content.
- [epr](/epr): Terminal/CLI Epub reader written in Python 3.6

### SDKMAN

- [flink](/flink): Scalable batch and stream data processing
- [gradle](/gradle): Open-source build automation tool based on the Groovy and Kotlin DSL
- [activemq](/activemq): powerful open source messaging server
- [ant](/ant): Java build tool
- [ballerina](/ballerina): Programming Language for Network Distributed Applications
- [coursier](/coursier): coursier is the Scala application and artifact manager
- [doctoolchain](/doctoolchain): docToolchain is a collection of scripts that makes it easy to create and maintain powerful technical documentation
- [kobweb](/kobweb): Kobweb is a Kotlin-based framework for creating websites and web applications
- [groovyserv](/groovyserv): Groovy's startup acceralator
- [hadoop](/hadoop): Framework for distributed processing of large data sets
- [infrastructor](/infrastructor): Infrastructor is a server provisioning and configuration management tool written in Groovy programming language
- [ki](/ki): Kotlin Language Interactive Shell
- [grails](/grails): A powerful Groovy-based web application framework for the JVM built on top of Spring Boot
- [maven](/maven): Java-based project management
- [mulefd](/mulefd): Mule flow call graphs and diagrams
- [btrace](/btrace): a safe, dynamic tracing tool for the Java platform
- [ktx](/ktx): npx for kotlin and the JVM,Install and execute jars or kotlin scripts just like any other command line utility
- [mcs](/mcs): Maven Central Search, or mcs for short, is a small CLI to query Maven Central from your command line
- [concurnas](/concurnas): Concurnas is an open source programming language designed for building reliable, scalable, high performance concurrent, distributed and parallel systems
- [connor](/connor): A commandline tool for resetting Kafka Connect source connector offsets
- [cxf](/cxf): An Open-Source Services Framework,helps you build and develop services using frontend programming APIs, like JAX-WS and JAX-RS
- [jmeter](/jmeter): Load testing and performance measurement application
- [karaf](/karaf): Karaf is the modulith runtime, supporting a wide range of frameworks and technologies
- [kscript](/kscript): Scripting enhancements for Kotlin
- [layrry](/layrry): A Launcher and API for Modularized Java Applications
- [micronaut](/micronaut): Generates Micronaut applications
- [mvnd](/mvnd): providing faster Maven builds using techniques known from Gradle and Takari
- [mybatis_migrations](/mybatis_migrations): A command line Database migrations tool
- [neo4j_migrations](/neo4j_migrations): Neo4j-Migrations is a database migration and refactoring tool that allows running Cypher scripts and programmatic refactorings in a controlled and repeatable fashion against one or more Neo4j database
- [pomchecker](/pomchecker): Maven POM syntax checker
- [quarkus](/quarkus): Quarkus is a Cloud Native, (Linux) Container First framework for writing Java applications
- [sbt](/sbt): Build tool for Scala projects
- [schemacrawler](/schemacrawler): SchemaCrawler is a free database schema discovery and comprehension tool
- [skeletal](/skeletal): A simple project creation tool that uses packaged templates
- [spark](/spark): spark is a multi-language engine for executing data engineering, data science, and machine learning on single-node machines or clusters
- [toolkit](/toolkit): toolkit is a client-side command line tool that supports multiple iot protocols
- [visualvm](/visualvm): VisualVM is an All-in-One Java Troubleshooting Tool

### Security

- [gosop](/gosop): Stateless CLI for GopenPGP
- [kyanos](/kyanos): Visualize the time packets spend in the kernel, watch & analyze in command line.
- [rustscan](/rustscan): The Modern Port Scanner
- [ezcheck](/ezcheck): An easy tool to calculate and check hash
- [easyrsa](/easyrsa): easy-rsa is a CLI utility to build and manage a PKI CA
- [horcrux](/horcrux): Tools for creating and recovering encrypted files
- [scapy](/scapy): interactive packet manipulation tool
- [openssl](/openssl): openssl is the most popular SSL cryptographic library tool available today, providing a versatile, robust, and full-featured toolkit
- [cfssl](/cfssl): cfssl is CloudFlare's PKI/TLS toolkit, an HTTP API server for signing, validating, and bundling TLS certificates
- [skate](/skate): skate is a personal key-value store tool
- [lynis](/lynis): lynis is a security auditing tool for systems based on UNIX
- [gopass](/gopass): unix password manager
- [scorecard](/scorecard): OpenSSF Scorecard - Security health metrics for Open Source
- [tfsec](/tfsec): Security scanner for your Terraform code
- [dnstwist](/dnstwist): Domain name permutation engine for detecting homograph phishing attacks, typo squatting, and brand impersonation
- [stegcloak](/stegcloak): StegCloak is a pure JavaScript steganography module designed in functional programming style, to hide text in plain sight - with key features like encryption and top-notch text compression. It can be used in social media or for any other covert communicat
- [grype](/grype): A vulnerability scanner for container images and filesystems
- [trivy](/trivy): Find vulnerabilities, security issues, and secrets in containers, Kubernetes, code repositories, cloud
- [ncat](/ncat): ncat is a feature-packed networking utility which reads and writes data across networks from the command line
- [nmap](/nmap): A tool for network detection and security auditing
- [nping](/nping): A network detection and analysis tool that is part of the Nmap tool suite
- [age](/age): age is a simple, modern and secure file encryption tool, format, and Go library
- [mc](/mc): MinIO Client (mc) provides a modern alternative to UNIX commands like ls, cat, cp, mirror, diff, find etc. It supports filesystems and Amazon S3 compatible cloud storage service (AWS Signature v2 and v4).
- [snyk](/snyk): snyk library and cli utility
- [sodium](/sodium): Sodium is a modern, easy-to-use software library for encryption, decryption, signatures, password hashing, and more

### Shell

- [pathman](/pathman): PATH management tool for managing PATH on Windows 10, Mac and Linux
- [direnv](/direnv): load and unload environment variables depending on the current directory
- [zx](/zx): Tools that allow you to write various types of scripts using js
- [powerline-go](/powerline-go): A Powerline like prompt for Bash, ZSH and Fish
- [shfmt](/shfmt): A shell parser, formatter, and interpreter
- [elvish](/elvish): A new shell developed using Go, suitable for users who want to perform complex data processing and interaction in the command line
- [xonsh](/xonsh): A Python-powered shell that allows users to mix Python and shell commands on the command line
- [nushell](/nushell): A Rust-powered shell with a modern user interface and powerful data processing capabilities
- [zsh](/zsh): The Z shell (Zsh) is a Unix shell that can be used as an interactive login shell and as a command interpreter for shell scripting
- [murex](/murex): A more intelligent shell and scripting environment with advanced features designed for usability, security, and productivity

### SSH

- [xxh-xxh](/xxh-xxh): The mission of xxh is to bring your favorite shell wherever you go through ssh without root access or system installations. Xonsh shell, fish, zsh, osquery and so on
- [assh](/assh): assh is a smart tool that was designed to wrap tightly around your SSH and enhance it, like a superhero suit that has various gadgets installed
- [ssh-audit](/ssh-audit): An SSH server & client configuration security auditing tool

### Terminal/TUI

- [tmux](/tmux): tmux is a terminal multiplexer.
- [zellij](/zellij): A terminal multiplexer for developers, ops-oriented people and anyone who loves the terminal
- [gum](/gum): Gum is an integrated Terminal UI command line tool that helps users write scripts with a user-friendly Command-line interface
- [kanban-python](/kanban-python): Terminal Kanban App written in Python
- [starship](/starship): The minimal, blazing-fast, and infinitely customizable prompt for any shell
- [tmuxp](/tmuxp): tmux session manager
- [asciigraph](/asciigraph): Go package to make lightweight ASCII line graph ╭┈╯ in command line apps with no other dependencies

### Test

- [hyperfine](/hyperfine): A command-line benchmarking tool.
- [lakefs](/lakefs): an open-source tool that transforms your object storage into a Git-like repository.
- [hey](/hey): HTTP load generator, ApacheBench (ab) replacement
- [oha](/oha): HTTP load generator that sends some payload to the web application and displays real-time tui
- [loadtest](/loadtest): Run load tests for your web application
- [goss](/goss): Goss is a YAML based serverspec alternative tool for validating a server’s configuration. It eases the process of writing tests by allowing the user to generate tests from the current system state
- [py-spy](/py-spy): Sampling profiler for Python programs

### Source Control Management

- [dvc](/dvc): Git for data scientists - manage your code and data together
- [semantic-release](/semantic-release): Automated semver compliant package publishing

### Git Services

- [act_runner](/act_runner): Act runner is a runner for Gitea based on Gitea fork of act
- [act](/act): Run your GitHub Actions locally
- [gh](/gh): GitHub's official command line tool is used to interact with GitHub in the Command-line interface
- [soft-serve](/soft-serve): soft-serve is a self-hostable Git server for the command-line
- [tea](/tea): tea is the official CLI for Gitea
- [gitea](/gitea): git self-hosted all-in-one software development service including Git hosting, code review, team collaboration, package registration and CI/CD
- [glab](/glab): gitlab cli
- [goreleaser](/goreleaser): goreleaser is a release automation tool for Go projects

### Git Tools

- [bit](/bit): `bit` is an experimental modernized git CLI built on top of git that provides happy defaults 
- [gitleaks](/gitleaks): gitleaks is a SAST tool for detecting and preventing hardcoded secrets like passwords, api keys, and tokens in git repos
- [gitui](/gitui): gitui is a terminal-based Git user interface tool
- [lazygit](/lazygit): A simple terminal UI for `git` commands
- [tig](/tig): tig is an ncurses-based text-mode interface for git
- [czg](/czg): Interactive CLI that generate standardized git commit messages
- [onefetch](/onefetch): Command-line Git information tool
- [jj](/jj): A Git-compatible VCS that is both simple and powerful
- [lefthook](/lefthook): Fast and powerful Git hooks manager for any type of projects
- [pre-commit](/pre-commit): A framework for managing and maintaining multi-language pre-commit hooks.
- [git-chglog](/git-chglog): CHANGELOG generator implemented in Go (Golang)

### WebAssembly

- [wasmtime](/wasmtime): A fast and secure runtime for WebAssembly
- [wasmer](/wasmer): Wasmer is a blazing fast and secure WebAssembly runtime
- [wasmedge](/wasmedge): A lightweight, high-performance, and extensible WebAssembly runtime for cloud native, edge, and decentralized applications
- [jco](/jco): JavaScript tooling for working with WebAssembly Components
- [wasm-tools](/wasm-tools): CLI and Rust libraries for low-level manipulation of WebAssembly modules

### Web

- [buku](/buku): buku is a powerful bookmark manager and a personal textual mini-web
- [webtorrent-cli](/webtorrent-cli): WebTorrent, the streaming torrent client. For the command line

### API Tools

- [httpie](/httpie): HTTPie CLI — modern, user-friendly command-line HTTP client for the API era.
- [httpx](/httpx): A fast and multi-purpose HTTP toolkit allow to run multiple probers using retryablehttp library, it is designed to maintain the result reliability with increased threads.
- [hurl](/hurl): runs HTTP requests defined in a simple plain text format

### Web Browser

- [gotty](/gotty): Share your terminal as a web application
- [trafilatura](/trafilatura): A Python package & command-line tool to gather text on the Web
- [ttyd](/ttyd): ttyd is a simple command-line tool for sharing terminal over the web
- [ddgr](/ddgr): ddgr is a cmdline utility to search DuckDuckGo (html version) from the terminal

### Web Infrastructure

- [ngxtop](/ngxtop): Real-time monitoring tool for nginx server
- [zola](/zola): A fast static site generator
- [caddy](/caddy): Fast and extensible multi-platform HTTP/1-2-3 web server with automatic HTTPS
- [hugo](/hugo): Hugo is a static site generator written in Go

### Web Templates

- [mkdocs](/mkdocs): a fast, simple and downright gorgeous static site generator that's geared towards building project documentation.

### Miscellaneous

- [nanoid](/nanoid): A tiny (116 bytes), secure URL-friendly unique string ID generator
- [navi](/navi): An interactive cheatsheet tool for the command-line
- [percol](/percol): Adds flavor of interactive filtering to the traditional pipe concept of shell
- [grex](/grex): A command-line tool and Rust library for generating regular expressions from user-provided test cases
- [restic](/restic): Restic is a backup program that is fast, efficient and secure
- [kopia](/kopia): Cross-platform backup tool for Windows, macOS & Linux with fast, incremental backups, client-side end-to-end encryption, compression and data deduplication
- [wtfutil](/wtfutil): WTF is the personal information dashboard for your terminal
- [thefuck](/thefuck): Terminal command debugging tool
- [pywal](/pywal): Pywal is a tool that generates a color palette from the dominant colors in an image
- [datasette](/datasette): An open source multi-tool for exploring and publishing data
- [atuin](/atuin): Atuin replaces your existing shell history with a SQLite database, and records additional context for your commands
- [invoice](/invoice): Command line invoice generator
- [easy-sharing](/easy-sharing): Sharing is a command-line tool to share directories and files from the CLI to iOS and Android devices without the need of an extra client app

### Other

- [carapace-bin](/carapace-bin): Carapace-bin provides argument completion for multiple CLI commands (full list), and works across multiple POSIX and non-POSIX shells.
- [emoj](/emoj): Find relevant emoji from text on the command-line
- [watchexec](/watchexec): watchexec is a simple, standalone tool that watches a path and runs a command whenever it detects modifications
- [shelljs](/shelljs): Portable Unix shell commands for Node.js
- [sncli](/sncli): Simplenote CLI (Simplenote is a simple and lightweight note-taking application designed to provide a clear and intuitive note management experience)
- [keep](/keep): A Meta CLI toolkit : Personal shell command keeper and snippets manager
- [jupyterlab](/jupyterlab): JupyterLab computational environment
- [bcat](/bcat): A pipe to browser utility
- [mapscii](/mapscii): MapSCII is a Braille & ASCII world map renderer for your console, based on OpenStreetMap
- [ulp](/ulp): ULP is a Locator Picker - a PathPicker clone for URLs
- [typos](/typos): Source code spell checker
- [revive](/revive): Fast, configurable, extensible, flexible, and beautiful linter for Go
- [cfn-lint](/cfn-lint): CloudFormation Linter
- [coala](/coala): Linting and Fixing Code for All Languages
- [qrencode](/qrencode): An open-source command-line tool and library for encoding data into QR code symbols
- [concat-md](/concat-md): CLI and API to concatenate markdown files and modify as necessary
- [funky](/funky): Funky takes shell functions to the next level by making them easier to define, more flexible, and more interactive.
