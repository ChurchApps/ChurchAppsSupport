---
title: "Pag-deploy ng API"
description: "I-deploy ang ChurchApps API sa AWS Lambda gamit ang CloudFormation, na sumasaklaw sa demo at prod workflow, preview ng change set, rollback, pag-upgrade ng schema ng database, at konpigurasyong SSM."
---

# Pag-deploy ng API

<div class="article-intro">

Ang mga ChurchApps API ay dine-deploy bilang mga AWS Lambda function sa pamamagitan ng CloudFormation template at deploy script sa Api repo (`deploy/template.json` at `deploy/deploy.mjs`). Tinatalakay ng pahinang ito ang mga deploy workflow, preview at rollback, mga pagbabago sa imprastraktura, at konpigurasyon para sa demo at production na environment.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up ang API nang lokal -- tingnan ang [Local API Setup](../api/local-setup.md)
- Magkaroon ng permiso na patakbuhin ang mga workflow na **Deploy Demo**, **Deploy Prod**, at **Rollback Prod** sa Api repository. Nasa mga GitHub Actions secret ng repository ang deploy credentials

</div>

## Paano Tumatakbo ang Deploy

Ang Api ay dine-deploy ng GitHub Actions lamang: tumatakbo ang **Deploy Demo** sa bawat push sa `main`, at manwal na sinisimulan ang **Deploy Prod** (workflow dispatch). Walang staging environment, at wala nang `deploy-demo` o `deploy-prod` script na patakbuhin mula sa sarili mong makina.

Bawat workflow ay:

1. Tinitingnan kung binabago ng release ang schema ng database o storage code, at ina-update muna ang mga SQLite worker kung oo (tingnan ang [Database Schema Upgrades](#database-migrations)).
2. Nagbu-build ng code (`yarn build`) at ng Lambda layer ng mga runtime dependency (`yarn build-layer`).
3. Nagpapatakbo ng `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Ina-update nito ang CloudFormation stack na `api-<Stage>` mula sa `deploy/template.json` sa pamamagitan ng change set. Hindi na ginagamit ang Serverless Framework at `serverless.yml`.
4. Tinitiyak na tumatakbo ang bawat function at malusog ang API.

Ipinapakita at sinusuri ang change set bago ito tumakbo. Anumang bagay maliban sa mga update ng Lambda code at konpigurasyon (at ang karaniwang pag-ikot ng Lambda version, layer version, at API Gateway deployment) ay humihinto sa job bago may magbago. Pagkatapos ng update, ikinukumpara ng script ang live na konpigurasyon ng bawat function sa template.

- **Preview** - Patakbuhin nang manwal ang workflow na may naka-check na `plan`, mula sa anumang branch. Gumagawa, nagpi-print, at nagbubura ito ng change set, at ipinapakita kung paano naiiba ang mga live na function sa build. Walang nagbabago.
- **Roll back** - Bawat deploy ay nagtatala ng `recorded release <id>`, at ang huling 10 release bawat stage ay pinananatili. Para sa production, patakbuhin ang **Rollback Prod** (`releases_back`, default na 1, o isang eksaktong `release_id`; i-check ang `plan` para sa preview). Para sa demo, patakbuhin ang **Deploy Demo** na may nakatakdang `rollback_release`. Ang rollback ay muling nagde-deploy ng template, code, at layer ng release na iyon.
- **Package nang walang AWS** - Ang `yarn deploy-package` ay nagbu-build at nagsusulat ng mga zip, ng template, at ng `.deploy/resolved-template.json` (napunan ang bawat value ng stage, at ang mga SSM value ay ipinapakita bilang `<ssm:/path>`) nang hindi ginagalaw ang AWS.

## Pagbabago ng Imprastraktura

Para magdagdag ng function, timer, REST route, o SSM setting, i-edit nang direkta ang `deploy/template.json`, kinokopya ang isang umiiral na block. Nakalista sa `README.md` ng Api ang mga resource na kailangan ng bawat uri ng pagbabago.

Dahil hinaharangan ng change-set gate ang anumang bago, subukan ang pagbabago sa pamamagitan ng pagpapatakbo ng workflow ng stage na may naka-check na `plan` mula sa iyong branch. Nakalista sa plan ang mga bagong resource. Pagkatapos mag-merge, mag-deploy na may `allow_changes` na nakatakda sa eksaktong mga entry na iyon, pinaghihiwalay ng kuwit, sa anyong `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (halimbawa `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Tanging ang mga nakalistang pagbabago lamang ang papasa, at ang entry na walang tumutugma ay nagpapabigo sa run. Nagde-deploy ang demo sa merge, kaya ang unang demo deploy ng ganitong pagbabago ay hihinto sa gate nang hindi nagbabago ng anuman: patakbuhin muli nang manwal ang **Deploy Demo** mula sa `main` na may `allow_changes`, saka ang **Deploy Prod** sa parehong paraan.

## Pag-upgrade ng Schema ng Database {#database-migrations}

Nakaimbak ang datos ng production at demo sa mga SQLite file sa mga pribadong worker server (tingnan ang [Database](../api/database.md)). Ina-upgrade ng mga worker ang mga file mismo, kaya walang hiwalay na hakbang ng migration na kailangang patakbuhin sa deploy:

- Ikinukumpara ng deploy workflow ang storage code sa huling na-verify na release. Kapag nagbago ito, ina-update at sinusuri muna ng workflow ang mga worker bago i-deploy ang API. Hindi ginagalaw ng ibang release ang mga worker.
- Ipinapadala lamang ng **Deploy Prod** ang pagbabago sa storage pagkatapos maging matagumpay ang deploy ng parehong commit sa demo.
- Tumatanggap ang file ng simbahan ng anumang kinakailangang upgrade bago pagsilbihan ng API ang simbahang iyon.

Binabawi ng **Rollback Prod** ang Lambda code lamang. Nananatiling na-upgrade ang mga file, kaya gumawa ng mga pagbabago sa schema na maaari pa ring gumana ng nakaraang bersyon ng API. Hindi kailanman ginagalaw ng pagpapatakbo ng workflow na may naka-check na `plan` ang storage.

Para sa hosted na operasyon gaya ng backup, pagsusuri, at recovery, tingnan ang [Hosted SQLite operations](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) sa Api repository.

## Ano ang Nalilikha

Bawat deployment ng API ay lumilikha o nag-a-update ng mga sumusunod na AWS Lambda function:

| Function | Layunin |
|----------|---------|
| `web` | HTTP request handler sa pamamagitan ng API Gateway |
| `mcpAuthorizer` | Pre-check ng token para sa mga request sa `/mcp` |
| `socket` | WebSocket connection handler |
| `timer15Min` | Mga indibidwal na email notification, kada 30 minuto (historikal ang pangalan) |
| `timerMidnight` | Mga pang-araw-araw na digest email |
| `timerScheduledTasks` | Mga pang-araw-araw na naka-iskedyul na gawain |
| `timerWebhooks` | Mga webhook delivery at naka-iskedyul na push, kada minuto |
| `migrate` | Kinukumpirma na naka-configure ang SQLite directory. Hindi na nito binabago ang schema |
| `sesFeedback` | Mga notification ng SES bounce at complaint mula sa SNS |

## Konpigurasyon ng Environment

Sa mga naka-deploy na environment, galing ang konpigurasyon sa **AWS SSM Parameter Store** sa halip na mga `.env` file. Binabasa ng deploy script ang mga SSM value na nakalista sa ilalim ng `Metadata.SsmParameters` sa `deploy/template.json` (mga path tulad ng `/demo/...` at `/prod/...`) at ipinapasa ang mga ito sa mga function bilang environment variable sa pamamagitan ng NoEcho stack parameter, kaya hindi kailanman naiimprenta ang mga ito. Dahil binabasa ang mga value sa oras ng deploy, mag-redeploy (o mag-rollback, na kumukuha ng bagong basa) pagkatapos mong palitan ang isa.

:::warning
Huwag kailanman i-commit ang production credentials sa repository. Ang lahat ng sensitibong konpigurasyon ay dapat na nakaimbak sa AWS SSM Parameter Store at kinukuha sa runtime.
:::

:::tip
Bawat merge sa `main` ay nagde-deploy muna sa demo environment. Subukan ang pagbabago mo doon (halimbawa sa [demo.b1.church](https://demo.b1.church)) bago patakbuhin ang Deploy Prod.
:::

## Mga Kaugnay na Artikulo

- **[Local API Setup](../api/local-setup.md)** -- Pag-set up ng API para sa development
- **[Module Structure](../api/module-structure.md)** -- Pag-unawa sa arkitektura ng Lambda function
- **[Web App Deployment](./web-apps.md)** -- Pag-deploy ng mga frontend application
