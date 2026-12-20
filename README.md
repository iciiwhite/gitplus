<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="GitPlus — GitHub project management in the terminal" />
</div>

<br />

<p align="center">
  <a href="#overview"><strong>Overview</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#features"><strong>Features</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#install"><strong>Install</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#configuration"><strong>Configuration</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#usage"><strong>Usage</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#structure"><strong>Structure</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#license"><strong>License</strong></a>
</p>

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="overview"></a>

## Overview

**GitPlus** is a lightweight, cross-platform terminal application written in Go that streamlines GitHub project management. Authenticate through GitHub OAuth2, browse your repositories in a terminal interface, create pull requests, and generate commit messages or PR descriptions with OpenAI without leaving your shell.

<br />

<div align="center">
  <img src="./assets/specs.svg" width="100%" alt="GitPlus Specs — Go, dist/gitplus, .env, MIT" />
</div>

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="features"></a>

## Features

<br />

<div align="center">
  <img src="./assets/features.svg" width="100%" alt="Features — GitHub OAuth2, Repository TUI, Pull Requests, AI Commit and PR Assist" />
</div>

<br />

<div align="center">
  <img src="./assets/workflow.svg" width="100%" alt="Command Workflow — Authorize, Browse, Open PR, AI Draft" />
</div>

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="install"></a>

## Installation

Clone the repository and compile the binary using the included `Makefile`:

```bash
git clone https://github.com/iciiwhite/gitplus.git
cd gitplus
make build
```

The compiled executable is placed at `dist/gitplus`.

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="configuration"></a>

## Configuration

Copy `.env.example` to `.env` and supply your credentials:

```bash
cp .env.example .env
```

```env
GITHUB_CLIENT_ID=your_github_oauth_app_client_id
GITHUB_CLIENT_SECRET=your_github_oauth_app_client_secret
OPENAI_API_KEY=your_openai_api_key
GITPLUS_PORT=8080
```

| Variable | Description | Default |
| :--- | :--- | :--- |
| `GITHUB_CLIENT_ID` | GitHub OAuth App client identifier | Required |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App client secret | Required |
| `OPENAI_API_KEY` | OpenAI API key for AI commit and PR suggestions | Required for `ai` |
| `GITPLUS_PORT` | Local HTTP port for the OAuth2 callback listener | `8080` |

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="usage"></a>

## Usage

Start the application:

```bash
./dist/gitplus
```

On first launch, GitPlus prompts you to authorize access with your GitHub account. Once connected, use the built-in commands:

| Command | Action |
| :--- | :--- |
| `list` | Refresh and display your GitHub repository list |
| `pr` | Start the interactive pull request workflow |
| `ai <diff or description>` | Request AI-generated commit messages and PR descriptions |

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="structure"></a>

## Repository Structure

```text
gitplus/
├── .github/workflows/   Continuous integration workflows
├── cmd/gitplus/         Application entrypoint
├── internal/            Core private packages
├── pkg/utils/           Shared utility helpers
├── .env.example         Environment configuration template
├── .gitignore           Git ignore rules
├── LICENSE              MIT License
├── Makefile             Build targets (outputs dist/gitplus)
├── go.mod               Go module definition
├── go.sum               Dependency checksums
└── README.md            Project documentation
```

<br />

<img src="./assets/loader-bar.svg" width="100%" alt="" />

<a id="license"></a>

## License

Released under the **MIT License**. See [`LICENSE`](./LICENSE) for full terms.

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="GitPlus — Manage GitHub cleanly from your terminal." />
</div>

<p align="center">
  <a href="https://github.com/iciiwhite/gitplus">Repository</a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/gitplus/fork">Fork</a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/gitplus/issues">Issues</a>
  &nbsp;&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/gitplus/blob/main/LICENSE">MIT License</a>
</p>
