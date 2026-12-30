# Pattynologies

Pattynologies is the public home for this organization's software.

- [pattynologies.com](https://pattynologies.com)
- [Learn](https://github.com/pattynologies/learn) — small AWS lessons, one step at a time
- [Mikepattyn.Email](https://github.com/pattynologies/Mikepattyn.Email) — .NET mail library
- [authress-sdk.rs](https://github.com/pattynologies/authress-sdk.rs) — Authress SDK for Rust

## How documentation works

Engineering pages live in the private Platform repository, under `docs/`. This page is the public map of that tree. It names folders and decision titles. It does not copy the pages.

Documentation is split into four kinds. A page belongs to one kind.

- **Tutorials** teach a path, from a starting point to a working result.
- **How-to guides** finish one task for someone who already knows the shape of the system.
- **Reference** states facts: names, versions, and settings.
- **Explanation** says why a choice was made.

Architecture decision records sit beside those four. They record a decision and its status. Research notes, security notes, and lesson source packs stay in their own folders. API collections are the private `.bruno` gitlink, not a folder under `docs/`.

## Folders

- `docs/tutorials` — learning path for running the workspace
- `docs/how-to` — task recipes for people who have the Platform repository
- `docs/reference` — toolchain, auth, and operator facts
- `docs/explanation` — why the Platform is shaped this way
- `docs/adr` — decision records; number, title, and status are listed below
- `docs/architecture` — diagram of the Platform
- `docs/migration` — notes left from earlier moves
- `docs/research` — source notes behind decisions
- `docs/security` — evaluations and response notes
- `docs/xai-collections` — lesson source packs for Learn

## How to add a page

People with access to the private Platform repository add a page there.

1. Put the new Markdown file in exactly one of `docs/tutorials`, `docs/how-to`, `docs/reference`, `docs/explanation`, or `docs/adr`.
2. Choose the folder by the job of the page: teach a path, finish a task, state a fact, or explain why.
3. Number a new decision record with the next free number. `0023` is unused. Take the next number after the highest number in the list below.
4. When a decision record is added, removed, or its status line changes, refresh the index from the Platform repository:

   ```bash
   node scripts/render-org-profile/render-org-profile.mjs
   ```

   Conventional-commit and push this repository (`pattynologies/.github`), pin that SHA in the docs gitlink, then conventional-commit the docs pin in the Platform repository. Do not pin `docs/org-profile` from the Platform repository.
5. When a top-level folder under `docs/` appears or disappears, edit the folder list above by hand, then conventional-commit and push this repository and pin docs the same way.
6. Leave child titles out of this page for how-to guides, security notes, research notes, and xAI collections.

## Decisions

<!-- adr-index:start -->
- 0001. Turbo, pnpm, and TypeScript CDK for this umbrella — Accepted (CDK language superseded by ADR 0002)
- 0002. C# .NET 10 CDK for platform infrastructure — Accepted
- 0003. One StackComposition per website — Accepted
- 0004. Per-environment BrandFrontend stacks — Accepted
- 0005. Rust Authress authorizer for Pattynologies admin — Accepted
- 0006. Authress AtelierAdmin for Umut Çolak — Accepted
- 0007. Shared BrandCdn hostname — Accepted
- 0008. Shared Angular 22 workspace, Learn stays public — Superseded by ADR 0059. The Teach project decision is superseded by ADR 0012
- 0009. Guest Authress for verzoeken and beoordelingen — Accepted
- 0010. Echo on one t3.micro; Function URLs only for IAM machine callers — Accepted (EC2 + role-not-page). Function URL door superseded by ADR 0014
- 0011. Learn is not in this umbrella — Superseded by ADR 0019
- 0012. Teach is not in this umbrella — Accepted
- 0013. DashboardFrontendStack for operator feature flags — Accepted
- 0014. Echo IAM RestApi for Chat and retrieval — Accepted
- 0015. DeliveryStage on Order for the operator purchase desk — Accepted
- 0016. AlienButNice is a website on this umbrella — Accepted (superseded in part by 0093)
- 0017. Echo dials a Learn-owned bot socket — Accepted
- 0018. alienbutnice.bot is its own website — Accepted (superseded in part by 0093)
- 0019. Learn is a public gitlink on pattynologies.com — Superseded by ADR 0022
- 0020. Angular 22 inside the alienbutnice.nl gitlink — Accepted (superseded in part by 0093)
- 0021. Meta match keys live on a TTL item, not the Order — Not recorded
- 0022. Learn is a project in the Angular workspace — Superseded by ADR 0059
- 0024. Learn keeps the Cname host and gains a same-origin analytics API — Accepted
- 0025. Echo says hello once when a learner opens a classroom chat — Accepted. Lore’s hello and the greeted mark are superseded by ADR 0095
- 0026. Learn classroom chat lives in one NgRx store — Accepted
- 0027. Echo Chat Lambda is a Python Echo Brain — Accepted
- 0028. Angular 22 inside the thebees gitlink — Accepted
- 0029. Angular 22 inside the Lore gitlink — Accepted
- 0030. Angular 22 inside the Clover gitlink — Accepted
- 0031. The Fleet host: three identities — Accepted. Decision 3 and the Echo project-name sentence are superseded by ADR 0039. Decision 15 is superseded by ADR 0040.
- 0032. Angular 22 inside the Link gitlink — Accepted
- 0033. Angular 22 inside the Sage gitlink — Accepted
- 0034. Angular 22 inside the Nyxkin gitlink — Superseded by ADR 0039. The gitlink is removed from this umbrella. The remote stays at pattynologies/nyxkin.ai.
- 0035. Nyxkin hall names live in DynamoDB — Superseded by ADR 0039. The halls site stays on pattynologies/nyxkin.ai and is outside this umbrella's CDK.
- 0036. Pattynologies code promotes by artifact version — Accepted (CDK deploy superseded in part by ADR 0038; Development packaging superseded in part by ADR 0077; object-version promotion superseded by ADR 0079)
- 0037. The organization profile maps private documentation — Accepted
- 0038. GitHub Actions does not deploy CDK — Accepted
- 0039. Nyxkin absorbs Echo — Accepted. Decision 5 is superseded by ADR 0040.
- 0040. The Nyxkin host replaces the Echo stacks — Accepted
- 0041. Echo speaks only to administrators — Accepted
- 0042. Bees vs Data Centers is an owned Unity project — Accepted
- 0043. Entanglement is an owned app on pattynologies.com — Accepted
- 0044. Entanglement stores hashed editor keys per customer — Accepted
- 0045. Entanglement digital packages reverse-charge a non-Dutch EU VAT ID — Accepted
- 0046. An Entanglement editor key leaves the order when the buyer saves it — Accepted
- 0047. Entanglement clean paths append index.html — Accepted
- 0048. Gallery pictures stay off the brand CDN — Accepted
- 0049. Public embeds show only cleared claims — Accepted
- 0050. Entanglement seat status is the action set — Accepted
- 0051. An Entanglement Account holds one package — Accepted
- 0052. A free Entanglement board requires sign-in — Accepted
- 0053. The Account holder opens boards with Google, not a pasted key — Accepted. The sentence that the board list lives on `/edit` is superseded by ADR 0054.
- 0054. The board list is /boards — Accepted
- 0055. An Account order returns to /boards — Accepted
- 0056. Board-linked editor keys on Account; seats are human-only — Accepted
- 0057. Seat invites and separate caps — Accepted
- 0058. The Owner removes a board from /boards — Accepted
- 0059. Each application is its own repository — Accepted
- 0060. Fleet shares one Angular library — Accepted (amended by ADR 0077)
- 0061. CDK projects are gitlinks — Accepted
- 0062. Docs, scripts, Docker, and Bruno are private gitlinks — Accepted
- 0063. Nyxkin .NET packages follow Fleet bounded contexts — Accepted
- 0064. Cybersecurity Mindfulness is its own StackComposition — Accepted
- 0065. Echo classifies, one collection per lesson, FIFO verdict — Accepted
- 0066. CDK sibling checkout uses CDK_GITLINK_TOKEN — Accepted
- 0067. Fleet member CI uses FLEET_LIBRARY_TOKEN — Accepted (amended by ADR 0078)
- 0068. Mainline board stores workflow posts — Accepted
- 0069. Production Mainline brain pauses before a GitHub write — Accepted
- 0070. CloudFormation execution policies live outside CDKToolkit — Accepted
- 0071. Mainline is its own Angular app — Accepted
- 0072. Store a capped CI failure excerpt on the run — Accepted
- 0073. Preview Mainline reads the Development board table — Accepted
- 0074. Mainline warns one minute before sign-out — Superseded by ADR 0081
- 0075. Store run start, finish, environment, and coverage — Accepted
- 0076. CI workflows gate lint, format, tests, and coverage — Accepted
- 0077. Gitlink versioned release — Accepted (dispatch, artifact copy, and umbrella pin superseded by ADR 0079)
- 0078. Fleet member sites install from GitHub Packages — Accepted
- 0079. The gitlink owns Development and Production publish — Accepted
- 0080. Sage and Link join the Fleet host as teachers — Accepted
- 0081. Mainline uses `@pattynologies/login` for Authress sessions — Accepted
- 0082. Mainline overview pushes one board row over /ws — Accepted
- 0083. Fleet working 👀 reaction — Accepted
- 0084. Echo ticket filing — Not recorded
- 0085. Mainline release notice and Echo embed — Not recorded
- 0086. Fleet Discord presence — Not recorded
- 0087. Echo Discord admin purge — Not recorded
- 0088. Nyxkin evaluation architecture — Not recorded
- 0089. Cybersecurity Mindfulness CMS admin portal — Accepted
- 0090. Unify the Fleet landings into one Nyxkin app — Accepted
- 0091. Nyxkin telemetry contract, metadata only — Accepted
- 0092. Nyxkin control and observability planes — Accepted
- 0093. AlienButNice hosting left this umbrella — Accepted
- 0094. New Entanglement boards are private — Accepted
- 0095. Learn lists teachers per classroom and does not greet — Accepted
<!-- adr-index:end -->
