---
title: "Spillelister"
description: "Grupper prekenene dine i serier i B1 Admin, slik at besøkende på B1.church-nettstedet ditt og i medlemsappen kan bla gjennom og følge hver prekenserie i riktig rekkefølge."
---

# Spillelister

<div class="article-intro">

Spillelister lar deg organisere prekenene dine i serier eller samlinger. Når besøkende blar gjennom preken-biblioteket ditt på B1.church-nettstedet ditt eller i medlemsappen, hjelper spillelister dem med å finne og følge en komplett prekenserie i riktig rekkefølge. Miniatyrbildet til en spilleliste erstatter også bildet for alle prekener i listen som ikke har et eget bilde.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Rediger gudstjenester** i delen **Innhold** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Ha en tittel, en beskrivelse og et miniatyrbilde i 16:9 (anbefalt 1280x720 piksler) klart for spillelisten din

</div>

## Se spillelister {#viewing-playlists}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Preken** og klikker på **Preken**.
2. Finn panelet **Spillelister** i høyre kolonne på siden **Preken** (over panelet **Podcast-feed**).
3. Panelet lister spillelistene dine etter tittel, med nyeste **Publiseringsdato** først, og en teller ved siden av overskriften **Spillelister**. Når du har mer enn fem, vises en boks **Søk i spillelister...** over listen; den søker i både tittel og beskrivelse. Hvis ingenting samsvarer, ser du «No playlists match your search».

Hold musepekeren over en spilleliste for å vise knappen **Rediger**.

## Opprette en spilleliste {#creating-a-playlist}

1. Klikk på **Add playlist** øverst i panelet **Spillelister**, eller, hvis du ikke har noen spillelister ennå, på **Create First Playlist** i det tomme panelet. Skjemaet **Create New Playlist** åpnes over panelet. (Hvis et prekenskjema var åpent, lukkes det.)
2. Under **Basic Information** skriver du inn en **Playlist Title** -- for eksempel tittelen på prekenserien, som «Trosgrunnlag» eller «Sommer i salmene» -- og en **Description** som gir besøkende en kort oversikt over serien.
3. Under **Publishing & Schedule** angir du **Publish Date**. Nye spillelister starter med dagens dato. Se [Hva publiseringsdatoen gjør](#what-the-publish-date-does) nedenfor.
4. Under **Thumbnail Image** klikker du på **Add Thumbnail**. En bildeeditor åpnes over skjemaet: velg et bilde, beskjær det til 16:9, og klikk på lagreknappen. Skjemaet viser det nye bildet, og knappen endres til **Change Thumbnail**. «Recommended size: 1280x720 pixels (16:9 aspect ratio)».
5. Klikk på **Save** for å opprette spillelisten, eller på **Cancel** for å forkaste den.

:::tip
Opprett spillelistene dine først, før du legger til prekener. Da kan du tilordne hver preken til riktig spilleliste underveis, i stedet for å organisere alt på nytt senere.
:::

## Redigere en spilleliste {#editing-a-playlist}

1. Hold musepekeren over en spilleliste i panelet **Spillelister** og klikk på **Edit**. Skjemaet **Edit Playlist** åpnes over panelet.
2. Endre hvilke som helst felt. Bruk **Change Thumbnail** for å beskjære et nytt bilde.
3. Klikk på **Save**, eller på **Cancel** for å la spillelisten stå som den var.

## Slette en spilleliste {#deleting-a-playlist}

1. Åpne spillelisten med **Edit** og klikk på **Delete**.
2. Bekreft «Are you sure you wish to delete this playlist?».

Når du sletter en spilleliste, slettes ikke prekenene i den. De blir værende i biblioteket ditt og viser **No Playlist** i prekenlisten, slik at du kan åpne hver enkelt og tilordne den til en annen spilleliste. Slett selve prekenene med [Slett valgte](./managing-sermons.md#deleting-several-sermons-at-once) hvis du ikke vil beholde dem.

## Hva publiseringsdatoen gjør {#what-the-publish-date-does}

Spillelistens **Publish Date** sorterer spillelistene dine (nyeste først, i B1 Admin og i medlemsappen), og vises ved siden av serien i appen. Den skjuler ikke spillelisten: en spilleliste vises så snart du lagrer den. Hvis du vil holde tilbake en serie til lanseringsdagen, gi *prekenene* en fremtidig **Publish Date** i stedet -- en preken holdes utenfor nettstedet, appen og podcast-feeden til sin egen publiseringsdato kommer. Se [Prekendetaljer](./managing-sermons.md#sermon-details).

## Legge til prekener i en spilleliste {#adding-sermons-to-a-playlist}

Når du [legger til eller redigerer en preken](./managing-sermons.md), tilordner du den til en spilleliste med nedtrekkslisten **Playlist** (eller lar den stå på **None**). Alle prekener som er tilordnet samme spilleliste, grupperes sammen og vises med nyeste først på nettstedet ditt og i appen. For å liste en preken i en andre serie også, åpner du den og bruker **Add to another playlist**, som lagrer en kopi av prekenen i den spillelisten.

:::info
Du kan også tilordne prekener til spillelister under [Masseimport](./bulk-import.md). Velg en spilleliste i nedtrekkslisten **Import Into Playlist** før du klikker på **Import**; en spilleliste er påkrevd der.
:::

## Slik vises spillelister for medlemmer {#how-playlists-appear-to-members}

Spillelister vises på B1.church-nettstedet ditt og i medlemsappen som samlinger man kan bla i. Besøkende kan:

- Se alle tilgjengelige prekenserier med et blikk, hver med sitt miniatyrbilde
- Klikke seg inn i en spilleliste for å se alle prekenene i serien, med nyeste først
- Se eller lytte til prekener i rekkefølge

Se [Prekener (medlemmer)](../../b1-church/content/sermons.md) for medlemsvisningen.

## Relaterte artikler {#related-articles}

- [Administrere prekener](./managing-sermons.md) -- Legg til enkeltprekener i spillelistene dine
- [Masseimport](./bulk-import.md) -- Importer flere prekener og tilordne dem til spillelister
- [Podcast-feed](./podcast-feed.md) -- Publiser prekenene dine som en podcast
