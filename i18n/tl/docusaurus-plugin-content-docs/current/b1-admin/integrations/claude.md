---
title: "Claude"
description: "Ikonekta ang B1 Admin sa Claude para makapagtanong tungkol sa attendance, giving, at mga grupo sa simpleng Ingles, na may opsyong mag-sign in o gumamit ng key na limitado ang permiso."
---

# Claude

<div class="article-intro">

Magtanong sa Claude tungkol sa iyong simbahan sa simpleng Ingles at sasagot ito mula sa iyong datos sa B1 -- kasama ang iyong mga aralin sa FreePlay at mga silid-aralan. Mga tanong tulad ng *"ilan ang first-time visitors na dumating kapag Linggo?"* o *"sino ang sumali sa small group ngayong buwan?"* -- o hilingin dito na gumawa ng bagay, tulad ng *"magdagdag ng bagong page sa aming website na tinatawag na Events."* Tatagal nang wala pang 3 minuto ang setup at hindi mo kailangan ng anumang teknikal na kasanayan o software para mai-install ito.

</div>

<div class="prereqs">
<h4>Ano ang Kailangan Mo</h4>

- **Isang Claude account.** **Gumagana ang libreng plan** -- magandang paraan para subukan ito. Gayunman, may araw-araw na limitasyon sa mensahe ang mga libreng account, at mabilis maubos ang mensahe kapag naghanap ka ng impormasyon sa B1, kaya kung gagamitin mo ito nang madalas, inirerekomenda namin ang **Claude Pro** (mga $20/buwan).
- **Ang iyong B1 login** -- ang parehong ginagamit mo sa B1 Admin.

</div>

:::tip Inirerekomenda -- libre subukan
Ang Claude ang pinakamadaling paraan para ikonekta ang B1 sa AI, at gumagana ito sa **libreng plan** ng Claude -- perpektong paraan para subukan ito ng iyong simbahan bago magbayad ng kahit ano.
:::

May dalawang paraan para kumonekta. **Ang Option 1 ang pinakamadali** -- walang key at walang kailangang i-install.

## Option 1 — Mag-sign in gamit ang B1 (pinakamadali)

Gumagana sa website ng Claude, sa desktop app ng Claude, at sa phone app ng Claude -- i-set up nang isang beses at gagana na sa lahat ng ito.

### Hakbang 1 — Buksan ang connector settings ng Claude

1. Pumunta sa [claude.ai](https://claude.ai) at mag-sign in (o gumawa ng libreng account).
2. I-click ang pangalan mo sa kaliwang ibabang sulok, pagkatapos ay **Customize** → **Connectors**. Kung hindi mo ito makita, i-click ang **Plugins** sa kaliwang menu.

### Hakbang 2 — Idagdag ang B1

1. I-click ang **Add**, pagkatapos ay **Add custom connector**.
2. **Name:** i-type ang `B1`.
3. **URL:** i-paste ang `https://api.churchapps.org/mcp`
4. Iwanan ang ibang opsyon gaya ng mga ito at i-click ang **Add**.

### Hakbang 3 — Mag-sign in sa B1

1. I-click ang **Connect**. Magbubukas ang pahina ng B1 sign-in.
2. Mag-log in gamit ang iyong B1 account. Kung kabilang ka sa higit sa isang simbahan, tiyaking pinangalanan ng pahina ang tamang simbahan ("Would you like to access the following data from *your church*…").
3. Ililista ng B1 ang hinihingi ng Claude (**All your permissions in this church**), sasabihing nairehistro ng app ang sarili nito sa B1, at kukumpirmahing ibabalik ka sa **claude.ai**. I-click ang **Allow**.
   Kung ikaw ay ChurchApps server admin, makikita mo rin ang checkbox na **Grant full server admin access**. Iwanan itong hindi naka-check maliban kung gusto mong magsagawa ang Claude ng mga aksyong sakop ng buong server, kabilang ang mga pagbabagong nakakaapekto sa ibang simbahan. Kapag naka-check ito, ni-renew ang access ng Claude tuwing 15 minuto at humihinto ito sa sandaling hindi ka na server admin.

Babalik ka sa Claude, at ipapakita ng B1 na konektado na ito.

### Hakbang 4 — Magtanong

Magsimula ng **bagong chat** at subukan ang:

- *"Ilan ang tao sa aming simbahan?"*
- *"Ilistahan ang aming mga aktibong grupo."*
- *"Ibuod ang giving ngayong buwan ayon sa fund."*
- *"Sino ang sumali sa simbahan sa nakalipas na 30 araw?"*

Sa unang pagkakataon, hihingi ang Claude ng pahintulot na gamitin ang B1 -- i-click ang **Allow**.

## Option 2 — Desktop extension na may B1 key

Gamitin ito kung mas gusto mong bigyan ang Claude ng key na may limitadong permiso (halimbawa, read-only lang). Gumagana ito sa desktop app ng Claude para sa Mac o Windows, at kailangan mo ng permiso para mamahala ng mga setting ng simbahan sa B1 para makagawa ng key.

### Hakbang 1 — Kunin ang Claude app

I-download ang Claude app mula sa [claude.com/download](https://claude.com/download), i-install ito, buksan, at mag-sign in.

### Hakbang 2 — Gumawa ng iyong B1 key

Ang key ang nagbibigay sa Claude ng access sa B1 ng *iyong* simbahan -- isipin ito bilang password na para lang sa Claude.

1. Mag-log in sa [B1 Admin](https://admin.b1.church) at pumunta sa [Settings → Developer](https://admin.b1.church/settings/developer).
2. Sa tab na **API Keys**, i-click ang **New API Key**.
3. **Name:** i-type ang `Claude`.
4. **Scopes:** lagyan ng tsek kung ano ang maaaring gawin ng Claude. Karamihan ng lugar ay may kahong **read** (tingin lang) at kahong **write** (gumawa ng pagbabago); ang forms ay may **forms:write** lang. Hindi sigurado? Lagyan lang ng tsek ang mga kahong **read** para magsimula -- maaari kang gumawa ng bagong key na mas maraming permiso sa susunod.
5. I-click ang **Save**, pagkatapos **Copy** ang key. Isang beses lang itong ipinapakita, kaya dumiretso sa Hakbang 3.

### Hakbang 3 — Idagdag ang B1 sa Claude

1. [I-download ang B1 extension](https://github.com/mbyrdLCS/b1-claude-connect/releases/latest/download/b1-churchapps.mcpb).
2. I-**double-click** ang na-download na file (`b1-churchapps.mcpb`). Bubukas ang Claude at ipapakita ang **B1 (ChurchApps)**.
3. I-click ang **Install**.
4. Kapag hinihingi nito ang iyong **B1 API key**, i-paste ang key mula sa Hakbang 2 at i-save.
5. **Ganap na i-quit ang Claude** (Mac: **Cmd+Q** · Windows: i-right-click ang icon ng Claude sa taskbar → **Quit**) at buksan ulit ito.

Kung hindi nabuksan ng double-click ang Claude, pumunta sa **Settings → Extensions → Advanced settings → Install Extension…** sa Claude at piliin ang na-download na file. Pagkatapos, magsimula ng bagong chat at magtanong.

:::tip Naka-install na ba ang extension?
Wala nang kailangang gawin -- gumagana ang FreePlay sa parehong koneksyon. Ang isang eksepsyon ay ang bersyon 1.1.0, na humihingi ng B1 email at password: i-download at i-install ulit ang extension para mag-update. Mananatili ang iyong key.
:::

## Ligtas ba Ito?

- Ang Claude ay makakakita lang ng datos ng **iyong simbahan**.
- **Naka-sign in (Option 1):** Hindi kailanman makakagawa ang Claude ng higit sa kayang gawin ng sarili mong B1 login. Ipinapakita ng B1 sign-in page kung ano ang hinihingi ng Claude bago mo i-click ang **Allow**.
- **Gamit ang key (Option 2):** Ang magagawa lang ng Claude ay ang pinapayagan ng key sa B1 -- ang key na may lagay na **read** lang ay makakatingin pero hindi kailanman makakapagbago ng anuman. Gumagana rin ang FreePlay sa parehong paraan, sa ilalim ng parehong key.
- **Para i-off ito:** Sa B1 Admin, pumunta sa **Settings → Developer** at i-revoke ang app sa ilalim ng **Connected Apps** (Option 1) o burahin ang key sa ilalim ng **API Keys** (Option 2). Agad na titigil ang access. Maaari mo ring i-click ang **Disconnect** sa B1 connector sa Claude.

## Magkano ang Gastos?

Libre ang koneksyon sa B1 -- bahagi ito ng ChurchApps. May libreng plan ang Claude mismo; ang Claude Pro (mga $20/buwan) ay nagbibigay ng mas maraming gamit. Tingnan ang [claude.com/pricing](https://claude.com/pricing).

## Mga Teknikal na Detalye

Ang natitirang bahagi ng pahinang ito ay para sa mga teknikal na user at AI assistant: mga scope, iba pang paraan ng pagkonekta, at kung paano ito gumagana.

### Mga Scope

Nakikipag-usap ang Claude sa B1 sa pamamagitan ng **Model Context Protocol (MCP) server** na nakapaloob sa B1 API (`https://api.churchapps.org/mcp`). Dumadaan ang bawat tawag sa parehong mga patakaran ng auth, permiso, at church-scoping gaya ng request mula sa B1 Admin. Limitado ang Claude sa **mga permiso at scope** ng API key, at hindi nito maaabot ang mga payment-provider webhook, OAuth client admin endpoint, o mga sign-in at password endpoint.

Mga karaniwang panimulang set ng scope:

- **Read-only na assistant:** `people:read`, `groups:read`, `attendance:read`, `donations:read`, `content:read`
- **Read + magdagdag ng notes / tasks:** idagdag ang `people:write`
- **Buong operational assistant:** idagdag ang mga katugmang `:write` scope na gusto mo

Ang key na may `donations:read` ay nagbibigay-daan sa Claude na buurin ang giving pero hindi makapagtala ng donasyon. Ang key na may `people:write` ay makapagdaragdag ng tao pero hindi makakakita ng donasyon. Tingnan ang [API Keys](/docs/developer/api/api-keys) para sa kayang gawin ng bawat scope.

### Iba pang paraan ng pagkonekta

#### Claude Code (CLI)

Sa terminal:

```bash
claude mcp add --scope user --transport http b1 https://api.churchapps.org/mcp \
  --header "Authorization: Bearer cak_<prefix>.<secret>"
```

Tapos na. Sa loob ng anumang session ng Claude Code, i-type ang `/mcp` para kumpirmahing konektado ang `b1` server, pagkatapos magtanong ng kahit ano tungkol sa iyong simbahan.

#### Claude Desktop — manual na config (advanced)

Kung mas gusto mong huwag gamitin ang extension, i-edit ang config file ng Claude Desktop:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Magdagdag ng entry na `b1` server na kumokonekta sa B1 sa pamamagitan ng `mcp-remote` (kailangan ang [Node.js](https://nodejs.org)):

```json
{
  "mcpServers": {
    "b1": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.churchapps.org/mcp",
        "--header", "Authorization:Bearer cak_<prefix>.<secret>"
      ]
    }
  }
}
```

I-restart ang Claude Desktop. Ipapakita ng connector menu sa chat composer ang `b1` kasama ang mga tool nito.

#### Claude.ai (web) — Custom Connector

Tingnan ang **Option 1** sa itaas. Gumagamit ang connector ng OAuth 2.1: nadidiskubre ng Claude ang authorization server ng B1 mula sa `https://api.churchapps.org/.well-known/oauth-protected-resource`, nagrerehistro ang sarili gamit ang Dynamic Client Registration, at nag-si-sign in gamit ang PKCE. Sa Team at Enterprise plan, maaaring kailangang idagdag muna ng may-ari ang connector para sa organisasyon. Hindi humihingi ng partikular na scope ang Claude, kaya ang consent page ay nag-aalok ng lahat ng permiso ng naka-sign in na user sa simbahang iyon. Hindi kailanman kasama ang access sa buong server (**Server.Admin**) maliban kung lagyan ng check ng server admin ang **Grant full server admin access** sa consent page -- tingnan ang [Server Admin Delegation](/docs/developer/api/connected-apps#server-admin-delegation). Bawiin ito sa ilalim ng **Settings → Developer → Connected Apps** sa B1 Admin.

### Paano ito gumagana

Naglalantad ang B1 API ng iisang MCP endpoint sa `/mcp`. Kumokonekta ang Claude dito, nag-a-authenticate gamit ang iyong `cak_…` key, at nakakakuha ng access sa apat na tool:

| Tool | Ano ang ginagawa nito |
|---|---|
| `list_endpoints` | Nililista ang mga REST endpoint na maaaring tawagin ng Claude, na maaaring i-filter ayon sa path. Ginagamit para sa discovery. |
| `describe_endpoint` | Nagbabalik ng maikling buod at halimbawang request/response para sa isang partikular na endpoint. |
| `api_call` | Aktuwal na tumatawag sa REST endpoint bilang naka-authenticate na user. |
| `describe_page_builder` | Gabay sa paggawa at pag-edit ng mga page ng website ng iyong simbahan, na binabasa ng Claude bago ito magtrabaho sa nilalaman ng website. |

Ito ang parehong `/membership/people`, `/giving/donations`, `/attendance/visits` at iba pang surface na ginagamit ng B1 Admin -- nalalapat ang bawat patakaran ng awtorisasyon nang eksakto. Nakalista sa ilalim ng `/lessons/*` ang mga endpoint ng FreePlay (lessons.church); ipinapasa ang mga tawag ng Claude sa kanila sa FreePlay bilang parehong user, na may parehong permiso.

### Kaligtasan at mga limitasyon

- **Paghihiwalay bawat simbahan.** Ang API key ay tumutukoy sa isang simbahan. Walang paraan ang Claude para makita ang datos ng ibang simbahan.
- **Nakabatay sa permiso.** Kung aalisin mo ang permiso sa taong gumawa ng key sa B1Admin, mawawala ito sa Claude sa susunod nitong tawag -- agad.
- **Maaaring bawiin.** Burahin ang key sa **Settings → Developer → API Keys** at agad magtatapos ang access ng Claude.
- **Blocklist.** Hindi matatawag sa pamamagitan ng MCP ang mga payment-provider webhook endpoint, OAuth client admin endpoint, at sign-in, registration, password, at two-factor endpoint.
- **Limitasyon sa laki ng response.** Hanggang 64 KB lang ang isang tool response para hindi mapuno ang context ng Claude ng mahahabang listahan -- paiikliin ng Claude ang query gamit ang mga filter kapag nangyari ito.
- **Audit trail.** Dumadaan ang mga pagbabago sa parehong audit log ng mga aksyon sa B1Admin; maaari mo itong suriin sa ilalim ng **Settings → Audit Log**.

### Pag-troubleshoot

**Humihingi ang Claude ng B1 email at password para gamitin ang FreePlay:** Bersyon 1.1.0 ng desktop extension ang gamit mo. I-download at i-install ulit para mag-update -- ang mas bagong bersyon ay gumagamit na lang ng key.

**Nag-uulat ang Claude ng "Unauthorized" o 401:** Nawawala, mali ang format, o binawi na ang bearer token. Kung gumamit ka ng extension, buksan ang **Settings → Extensions → B1 (ChurchApps)** sa Claude at i-paste ulit ang key. Kung hindi, suriin muli ang header na `Authorization: Bearer cak_…` (bigyang-pansin ang espasyo at ang literal na `Bearer`).

**Nagbabalik ng 403 ang isang tool call:** Walang scope ang API key para sa endpoint na iyon. Magdagdag ng scope sa **Settings → Developer → API Keys** (kailangan mong gumawa ng bagong key -- hindi mapapalitan ang scope sa mismong key) at i-paste ang bagong key sa settings ng extension o sa config ng Claude.

**Hindi mahanap ng Claude ang isang endpoint:** Hilingin dito na tawagin ang `list_endpoints` na may filter, hal. *"use list_endpoints with filter 'donations' to find the right path"*. Galing sa live API ang imbentaryo ng route, kaya anumang maaabot mo gamit ang `curl` ay naroon.

**Lokal na development:** Palitan ang `https://api.churchapps.org/mcp` ng `http://localhost:8084/mcp` -- parehong auth, parehong tool.

## Mga Kaugnay

- [API Keys](/docs/developer/api/api-keys) — buong reference ng mga scope
- [MCP Server (developer reference)](/docs/developer/api/mcp) — mga detalye ng protocol at schema ng tool
- [ChatGPT](./chatgpt.md) — parehong ideya, para sa mga modelo ng OpenAI
