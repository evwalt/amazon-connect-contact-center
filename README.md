# Amazon Connect Vanity Number Generator

A take-home assignment demonstrating an Amazon Connect contact flow that converts caller phone numbers to vanity numbers, stores and ranks results in DynamoDB, announces the top matches using Amazon Connect text-to-speech (Matthew voice), and exposes recent call activity through a Cloudscape React dashboard.

## Quick Review

| Item | Value |
|---|---|
| **Phone number** | +1 (888) 213-1948 |
| **Live dashboard** | <http://vanity-web-141262468065.s3-website-us-west-2.amazonaws.com> |

## Highlights

- CDK-based infrastructure deployment (preferred final deployment path)
- Amazon Connect contact flow deployed automatically through CDK
- Automatic Amazon Connect phone number association through CDK
- Custom Amazon Connect voice configuration (Matthew)
- Amazon Connect flow logging enabled through infrastructure-as-code
- Cloudscape React dashboard showing the 5 most recent callers
- 95 automated tests with 100% coverage

Call the number from any phone to hear 3 vanity options. Your call appears in the dashboard within seconds.

## Assignment Coverage

| | Requirement | Where |
|---|---|---|
| ✅ | Vanity number Lambda — converts caller number, scores candidates, stores top 5 in DynamoDB, returns top 3 | `src/vanity-converter/` |
| ✅ | Amazon Connect contact flow — speaks top 3 results via TTS | [Contact flow design](docs/ARCHITECTURE.md#contact-flow-design) |
| ✅ *bonus* | SAM + CDK deployment packages with full setup instructions | `infrastructure/template.yaml`, `infrastructure/cdk/` |
| ✅ *super bonus* | Cloudscape React dashboard — last 5 callers, publicly hosted | [Live dashboard](http://vanity-web-141262468065.s3-website-us-west-2.amazonaws.com) · `web/` |
| ✅ | Design decisions and rationale (12 documented) | [docs/DECISIONS.md](docs/DECISIONS.md) |
| ✅ | Struggles, shortcuts, and more-time items | [docs/ENGINEERING_NOTES.md](docs/ENGINEERING_NOTES.md) |
| ✅ *bonus* | Architecture diagram | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [Screenshots](#screenshots) |

## Table of Contents

- [Quick Review](#quick-review)
- [Highlights](#highlights)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Local Development](#local-development)
- [Deployment](#deployment)
    - [CDK (recommended)](#cdk-recommended)
    - [SAM (original)](#sam-original)
    - [Web dashboard](#web-dashboard)
- [Testing the Solution](#testing-the-solution)
- [Screenshots](#screenshots)
- [Documentation](#documentation)

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full architecture diagram and component breakdown.

## Prerequisites

- Node.js 24.x (current Active LTS, matching the Lambda `nodejs24.x` runtime)
- AWS CLI configured with appropriate credentials
- An Amazon Connect instance with a claimed phone number
- **CDK deployment (recommended):** AWS CDK CLI (`npm install -g aws-cdk`) — automates contact flow and phone number association
- **SAM deployment (original):** AWS SAM CLI 1.174 or newer (`brew install aws-sam-cli`; older releases pass an npm flag that npm 12 rejects, so `sam build` fails) — deploys Lambda/DynamoDB/API; Connect wiring is manual

## Project Structure

```
.
├── src/
│   ├── vanity-converter/   # Lambda invoked by Connect
│   └── recent-callers/     # Lambda invoked by API Gateway for the web app
├── tests/unit/             # Jest unit tests (95 tests, 100% coverage)
├── web/                    # Cloudscape React app (Vite)
├── infrastructure/         # SAM template + CDK stack
├── docs/                   # Architecture, decisions, engineering notes
└── scripts/                # Local dev helpers (demo-vanity)
```

## Local Development

### 1. Install dependencies

```bash
npm install
```

### 2. Run unit tests

```bash
npm test
```

### 3. Type-check

```bash
npm run build
```

### 4. Build Lambda bundles

```bash
npm run build:sam
```

## Deployment

Two deployment paths are available. **CDK is recommended** — it deploys all infrastructure including the contact flow and phone number association automatically.

### CDK (recommended)

See [`infrastructure/cdk/README.md`](infrastructure/cdk/README.md) for full instructions. Summary:

```bash
cd infrastructure/cdk && npm install
export CONNECT_INSTANCE_ID=<your-instance-id>
export CONNECT_PHONE_NUMBER_ID=<your-phone-number-id>
npm run deploy
```

This deploys Lambda, DynamoDB, API Gateway, the contact flow, and associates the phone number — no manual Connect console steps required. The web dashboard is a separate step; see [Web dashboard](#web-dashboard) below.

### SAM (original)

#### 1. Build Lambda bundles

```bash
npm run build:sam
```

#### 2. Deploy (guided first run)

```bash
sam deploy --template-file infrastructure/template.yaml --guided
```

Settings are saved to `samconfig.toml`. Subsequent deploys:

```bash
sam deploy --template-file infrastructure/template.yaml
```

#### 3. Wire up Amazon Connect

After deploying:

1. Note the `VanityConverterFunctionArn` from the SAM output.
2. In the Amazon Connect console, go to **AWS Lambda** and add the function ARN to the allowed list.
3. Import `infrastructure/contact-flow.json` as a new contact flow:
   - In the Connect console, go to **Routing → Contact flows**, click **Create contact flow**, then use the **Import flow** option from the editor's top-right menu.
   - In the imported flow, open the **Invoke AWS Lambda function** block and replace the existing Lambda ARN with the `VanityConverterFunctionArn` from the SAM output. (The JSON file contains an account-specific ARN that must be updated.)
   - Save and publish the flow.
4. Assign the contact flow to your claimed phone number.

### Web dashboard

Applies to both CDK and SAM. The CDK stack deploys backend resources only — the web dashboard is built and deployed separately.

The dashboard is live at:

> **<http://vanity-web-141262468065.s3-website-us-west-2.amazonaws.com>**

**Reviewer note:** `npm run deploy:web` syncs the built app to the author's S3 bucket (`vanity-web-141262468065` in account `141262468065`) and is not portable to a different account. Reviewers who want to run the dashboard against their own deployed stack should use local development instead:

```bash
echo "VITE_API_URL=<RecentCallersApiUrl>" > web/.env.local
npm run dev:web   # hot-reloading at http://localhost:5173
```

To deploy to your own account, create an S3 bucket with static website hosting enabled and update the `deploy:web` script in `package.json` to reference your bucket name before running it.

## Testing the Solution

1. Call **+1 (888) 213-1948** from any phone.
2. Listen for 3 vanity number options. (The subscriber portion of this number contains two digits that have no telephone keypad letter mapping — vanity results will include literal digits in those positions. See [DECISIONS.md §1](docs/DECISIONS.md#1-defining-best-vanity-numbers) for the edge-case documentation.)
3. Open the [live dashboard](http://vanity-web-141262468065.s3-website-us-west-2.amazonaws.com) — your number should appear as the most recent caller. Reload the page if you opened it before calling.

## Screenshots

**Architecture diagram:**

![Architecture diagram](docs/screenshots/architecture-diagram.png)

**Contact flow in Amazon Connect:**

![Contact flow](docs/screenshots/contact-flow.jpg)

**Recent Callers web dashboard:**

![Recent Callers dashboard](docs/screenshots/web.jpg)

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System diagram, component descriptions, Connect setup |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Design decisions, tradeoffs, and rationale |
| [docs/ENGINEERING_NOTES.md](docs/ENGINEERING_NOTES.md) | Process notes, struggles, shortcuts, and what I'd do with more time |
