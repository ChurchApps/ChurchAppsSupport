---
title: "Podcast-Feed"
description: "Veröffentlichen Sie Ihre Predigten in B1 Admin als Podcast: Feed-Adresse finden, Audiodateien zu Predigten hinzufügen, wissen, was der Feed enthält, und ihn bei Apple Podcasts oder Spotify einreichen."
---

# Podcast-Feed

<div class="article-intro">

B1 Admin erzeugt automatisch einen Podcast-RSS-Feed für Ihre Gemeinde. Jede Predigt, der eine direkte Audio- oder Videodatei angehängt ist, wird zu einer Folge, sodass Mitglieder Ihren Predigten in Apple Podcasts, Spotify oder jeder anderen Podcast-App folgen können. Sie müssen nichts einschalten; Sie brauchen nur Audio an Ihre Predigten anzuhängen und die Feed-Adresse an die Verzeichnisse weiterzugeben, in denen Sie aufgeführt werden möchten.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Abschnitt **Inhalt** Ihrer Rolle. Falls Sie keinen Zugriff haben, lesen Sie [Rollen & Berechtigungen](../settings/roles-permissions.md).
- Mindestens eine Predigt mit einer **Audio-Datei-URL** (oder einem direkten Link zu einer `.mp3`-, `.m4a`- oder `.mp4`-Datei). Ein Feed ohne Folgen wird von den meisten Verzeichnissen abgelehnt.
- Laden Sie Ihr **Logo für helle Hintergründe** unter [Erscheinungsbild](../website/appearance.md#logo-and-branding) hoch; es wird als Podcast-Cover verwendet.

</div>

## Ihre Feed-Adresse finden

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Predigten** auf und klicken Sie auf **Predigten**.
2. Im rechten Bereich, unter dem Feld **Wiedergabelisten**, finden Sie das Feld **Podcast-Feed**. Es zeigt Ihre Feed-Adresse, die mit `/sermons/rss/` gefolgt von der ID Ihrer Gemeinde endet, und den Hinweis „Reichen Sie diese URL bei Apple Podcasts / Spotify ein. Nur Predigten mit einer Audio- oder Videodatei sind enthalten.“.
3. Klicken Sie auf das Kopiersymbol neben der Adresse. „Podcast-Feed-URL kopiert“ bestätigt, dass sie in Ihrer Zwischenablage liegt.

Der Feed ist öffentlich und erfordert keine Anmeldung. Sie können ihn daher in jede Podcast-App einfügen, um ihn vor dem Einreichen irgendwo anzusehen.

## Welche Predigten enthalten sind

Der Feed wird jedes Mal aus Ihrer öffentlichen Predigtbibliothek erzeugt, wenn eine Podcast-App ihn abruft, sodass er immer aktuell ist. Eine Predigt wird zu einer Folge, wenn:

- Sie eine **Audio-Datei-URL** hat oder ihr Videolink eine direkte Mediendatei ist, die auf `.mp3`, `.m4a` oder `.mp4` endet. Predigten, die nur einen YouTube-, Vimeo- oder Facebook-Player einbetten, bleiben außen vor, weil Podcast-Apps eine herunterladbare Datei benötigen.
- Ihr **Veröffentlichungsdatum** heute oder früher liegt oder keines hat. Eine Predigt mit einem künftigen Datum tritt an diesem Tag in den Feed ein.

Jede Folge übernimmt den **Titel**, die **Beschreibung**, das **Veröffentlichungsdatum**, die **Gesamtdauer der Predigt** (als Länge der Folge angezeigt) und das **Vorschaubild** (als Cover der Folge) der Predigt. Die Folgen sind vom neuesten zum ältesten sortiert.

:::info
Dauerhafte Live-URLs verweisen auf einen Live-Player statt auf eine Datei und bleiben daher außen vor.
:::

## Feed-Titel und Cover

Titel und Autor des Podcasts sind der Name Ihrer Gemeinde, wie er unter [Gemeindeeinstellungen](../settings/church-settings.md) festgelegt ist. Das Cover der Sendung ist Ihr **Logo für helle Hintergründe** aus **Website > Erscheinungsbild**. Podcast-Verzeichnisse erwarten quadratische Cover mit mindestens 1400 × 1400 Pixeln; ein breites Logo kann daher von manchen Verzeichnissen abgelehnt oder beschnitten werden. Der Feed wird auf Englisch und in der Kategorie **Religion & Spiritualität > Christentum** veröffentlicht.

## Audio zu einer Predigt hinzufügen

Auf drei Wegen gelangt eine abspielbare Datei in eine Predigt:

- **Einen Link einfügen.** Öffnen Sie die Predigt mit **Bearbeiten** und fügen Sie einen direkten Link zu einer MP3- oder M4A-Datei in **Audio-Datei-URL (für Podcast)** ein; klicken Sie dann auf **Speichern**. Der Link muss auf die Datei selbst zeigen (er endet meist auf `.mp3` oder `.m4a`), nicht auf eine Podcast-Seite oder eine Feed-Adresse. Siehe [Predigtdetails](./managing-sermons.md#sermon-details).
- **Eine Datei hochladen.** Öffnen Sie eine bereits gespeicherte Predigt, klicken Sie unter dem Feld **Audio-Datei-URL** auf **Audio hochladen**, wählen Sie eine MP3- oder M4A-Datei (bis zu 25 MB), und die URL wird automatisch eingetragen. Klicken Sie auf **Speichern**.
- **Einen bestehenden Podcast importieren.** Sind Ihre Predigten bereits anderswo als Podcast veröffentlicht, wählen Sie **Predigt hinzufügen > Massenimport > Podcast-RSS-Feed**, um die Folgen in einem Durchgang als Audio-Predigten zu übernehmen. Siehe [Podcast-Episoden importieren](./bulk-import.md#importing-podcast-episodes).

Eine Predigt kann sowohl ein Video (für Ihre Website und App) als auch eine Audiodatei (für den Feed) haben; der Feed verwendet die Audiodatei.

## Ihren Feed einreichen

Jedes Verzeichnis fragt Sie einmal nach der Feed-Adresse und prüft sie danach selbstständig in seinem eigenen Rhythmus auf neue Folgen.

1. **Apple Podcasts** – Melden Sie sich bei Apple Podcasts Connect an, legen Sie eine neue Sendung mit einem RSS-Feed an und fügen Sie Ihre Feed-URL ein. Apple prüft neue Sendungen, bevor sie aufgeführt werden.
2. **Spotify** – Wählen Sie in Spotify for Podcasters die Option, einen bereits gehosteten Podcast hinzuzufügen, und fügen Sie Ihre Feed-URL ein; Sie bestätigen die Inhaberschaft per E-Mail.
3. **Andere Apps und Verzeichnisse** (Amazon Music, Pocket Casts, Overcast und so weiter) – Jede hat eine Option „Podcast per RSS hinzufügen“, die dieselbe URL akzeptiert.

Nach der Aufnahme erscheinen neue Predigten in jeder App, sobald sie den Feed das nächste Mal liest, in der Regel innerhalb weniger Stunden nach dem Veröffentlichungsdatum der Predigt.

:::tip
Tragen Sie vor der Veröffentlichung bei jeder Predigt die **Gesamtdauer der Predigt** und ein möglichst quadratisches **Vorschaubild** ein. Podcast-Apps zeigen die Dauer in ihren Folgenlisten und verwenden das Vorschaubild als Folgenbild.
:::

## Podcast-Feed, Podcast-Import und das Element Podcast

B1 hat drei Podcast-Funktionen, die leicht verwechselt werden:

- **Podcast-Feed** (diese Seite) veröffentlicht *Ihre* Predigten *nach außen* in Podcast-Apps.
- **Podcast-RSS-Feed-Import** im [Massenimport](./bulk-import.md#importing-podcast-episodes) kopiert Folgen eines Podcasts, den Sie bereits betreiben, *in* Ihre Predigtbibliothek als Audio-Predigten.
- Das Element **Podcast** im [Seiteneditor der Website](../website/page-editor.md) zeigt Folgen eines beliebigen externen Feeds auf einer Seite Ihrer Website an, ohne sie in Ihre Bibliothek aufzunehmen.

## Verwandte Artikel

- [Predigten verwalten](./managing-sermons.md) – Predigten anlegen und Audiodateien anhängen
- [Massenimport](./bulk-import.md) – Folgen eines bestehenden Podcasts importieren
- [Erscheinungsbild](../website/appearance.md) – Das Logo hochladen, das als Podcast-Cover verwendet wird
- [Predigten (Mitglieder)](../../b1-church/content/sermons.md) – wie Mitglieder Audio-Predigten in der App hören
