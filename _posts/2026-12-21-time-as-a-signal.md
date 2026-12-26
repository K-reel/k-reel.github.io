---
title: "Time as a Signal: Hunting Coordinated Abuse in Open Source Ecosystems"
short_title: "Time as a Signal"
date: 2026-12-21 12:00:00 +0000
categories: [GitHub Investigations]
tags: [Threat Hunting, Temporal Analysis]
image:
  path: /assets/img/posts/time-as-a-signal/cover.png
  alt: "A melting brass pocket watch draped over an obsidian cube, with glowing network connections against a dark landscape."
description: "How timing, frequency, sequence, and speed, combined with content and context, can help defenders identify coordinated abuse across open source ecosystems."
---

Threat actors rely on automation to conduct cyberattacks at speed and scale. This automation leaves observable temporal footprints: when malicious activity occurs, how frequently it recurs, how actions relate to one another, and how attacks spread across accounts, systems, and platforms.

Defenders can combine these temporal relationships with content and context to uncover coordinated abuse, discover related malicious activity, track evolving campaigns, and identify opportunities to disrupt attacks before they reach their full scale.

**Key Findings and Judgments:**

* **The speed at which a campaign expands can create opportunities for earlier detection.** In October 2026, the threat actor behind [GhostAction](https://blog.gitguardian.com/ghostaction-github-actions-supply-chain-attack-returns/) deployed updated credential-stealing code to 160 victims identified in earlier campaign activity. Less than 30 minutes later, the threat actor began pushing the malicious code across approximately 28,000 additional GitHub repositories. Detecting the initial wave could give defenders time to investigate and contain the attack before it spreads further.
* **Recurring event sequences are powerful hunting signals.** The [Gheist](https://www.wiz.io/blog/gheist-attempted-scaled-abuse-of-stolen-github-tokens-stumbles) credential theft campaign used more than 850 compromised accounts to plant malicious code across more than 13,500 repository branches. Historical analysis identified repeated sequences in which malicious workflows were introduced just 1 or 2 seconds after a new branch was created. Hunting for recurring sequences of rapid activity, combined with an examination of the code being introduced, can help defenders identify related malicious deployments.
* **Synchronization can expose coordination between seemingly unrelated accounts.** During the [WFX Phantom](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer) credential theft campaign, GitHub searches returned more than 63,000 requests associated with the threat actor’s efforts to test access to software repositories. Researchers observed bursts of nearly identical requests originating from different accounts within 1 or 2 seconds of one another, using stolen access tokens issued to the Fly.io GitHub App. Correlating the timing and nature of these actions with their shared authentication mechanism can help defenders identify coordinated abuse across compromised identities.
* **Threat actors use automation to manufacture trust.** In [Operation Muck and Load](https://k-reel.github.io/malicious-go-module-exposes-github-malware-lure-network/), the threat actor configured automated workflows with an every-minute schedule to manufacture commit activity, making malware lure repositories appear actively maintained. In another campaign spanning [Hugging Face and GitHub](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/), the threat actor published approximately 1,500 lure repositories over 11 hours, averaging one new repository every 30 seconds. Examining the frequency, timing, and substance of repository activity can help defenders distinguish genuine software development from automated efforts to manufacture credibility.
* **Time is most useful when combined with content and context.** The timing, frequency, sequence, and speed of related actions can help defenders identify suspicious activity that might otherwise go unnoticed. Examining what those actions accomplish, who performs them, and how they differ from legitimate activity helps defenders determine their security significance.

This research draws on real-world attacks across open source ecosystems to show how defenders can use time as a signal to guide threat hunting and develop new detections.

## **Synchronize Your Watches: The Flash Mob Effect**

*WFX Phantom: How Seemingly Unrelated Accounts Exposed a Coordinated Operation*

When strangers in a crowded public square suddenly break into the same choreographed dance routine, the synchronization of their movements gives the flash mob away. Threat hunters can apply the same principle to identify coordinated activity across seemingly unrelated accounts.

In November 2026, researchers documented [WFX Phantom](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer), a large-scale software supply chain campaign that abused compromised GitHub accounts to inject malware designed to steal credentials from continuous integration and continuous delivery (CI/CD) environments.

Public reporting estimates that the campaign involved approximately 4,800 compromised accounts. By the morning of November 12, 2026, GitHub searches returned more than 63,000 pull requests associated with the threat actor's reconnaissance activity.

Using stolen access tokens, the threat actor submitted seemingly harmless pull requests proposing minor changes to project documentation. These requests served to test access to repositories ahead of malicious code deployment.

Researchers examining 173 reconnaissance pull requests originating from 19 accounts identified a common authentication mechanism: stolen access tokens issued to the Fly.io GitHub App. Fly.io is a cloud platform that allows developers to deploy and run applications directly from their GitHub repositories. These access tokens allowed the application to act on behalf of individual users. By abusing them, the threat actor could operate under different identities while retaining a common authentication mechanism.

On November 11 – 12, 2026, groups of 4 to 7 seemingly unrelated accounts submitted nearly identical pull requests within 1 or 2 seconds of one another.

These observations provide threat hunters with 3 complementary signals:

* **Time:** Seemingly unrelated accounts performing similar actions within seconds of one another.
* **Content:** Nearly identical changes to project documentation across multiple repositories.
* **Context:** Compromised access tokens issued to the same GitHub application.

![Three complementary signals: events one to two seconds apart, nearly identical changes, and the same GitHub App converge on suspicious coordination.](/assets/img/posts/time-as-a-signal/figure-1-time-content-context.png)
*Image 1: Combining time, content, and context to identify suspicious coordination across seemingly unrelated accounts.*

By correlating the content, timing, and authentication context of these seemingly harmless documentation changes, defenders can uncover suspicious coordination before the threat actor deploys malicious code.

Legitimate development tools routinely perform synchronized operations across thousands of repositories. Examining whether the nature and timing of those operations are consistent with the application’s intended purpose and historical behavior can help defenders identify potentially compromised credentials.

**Malicious Code, Reverted in 12 Seconds**

WFX Phantom also demonstrates how quickly a threat actor can introduce and remove malicious code, leaving a repository looking as though nothing happened.

On November 11, 2026, the threat actor injected credential-stealing code into an existing GitHub Actions workflow in the `drunomics/nuxtjs-drupal-ce` repository. Just 12 seconds later, a subsequent commit restored the workflow to its previous state.

![GitHub commit diff showing credential-stealing code introduced into a GitHub Actions workflow under the guise of build cache maintenance.](/assets/img/posts/time-as-a-signal/figure-2-wfx-phantom-workflow.png)
*Image 2: Credential-stealing [code](https://github.com/drunomics/nuxtjs-drupal-ce/commit/deb537f3a70100e9ff079e1a050e30938ab20af2) injected into the `drunomics/nuxtjs-drupal-ce` GitHub Actions workflow under the guise of routine build cache maintenance. November 11, 2026\.*

The threat actor also sought to cover their tracks by deleting workflow execution records and their associated logs. An examination of the same repository’s GitHub Actions history identified a gap between runs \#1963 and \#1965, where run \#1964 was missing. Although consistent with the campaign’s concealment tactics, the missing record does not establish whether the malicious code executed successfully.

**Following the Behavior Rather Than the Hash**

Further analysis of historical WFX Phantom workflows conducted for this publication confirmed similarities in how the malware collected credentials and differences in how it attempted to exfiltrate them, including direct HTTP uploads and Telegram-based data transmission.

Changes in exfiltration mechanisms and infrastructure complicate detections that rely solely on known file hashes, IP addresses, and domains. By correlating similarities in malicious functionality with the timing of events and account activity, threat hunters can identify and track related attacks even as the malware evolves.

WFX Phantom demonstrates how the timing and sequence of events can create detection opportunities at multiple stages of an attack, from synchronized reconnaissance and rapid deployment of malicious code to attempts to erase evidence of the compromise.

## **Like Clockwork**

*Gheist: Hunting Malicious Activity by Its Rhythm*

Sometimes, what gives an attack away is the timing and sequence of the actions surrounding it.

In October 2026, researchers documented [Gheist](https://www.wiz.io/blog/gheist-attempted-scaled-abuse-of-stolen-github-tokens-stumbles), a large-scale credential-stealing campaign involving more than 850 compromised GitHub accounts and more than 13,500 malicious branches.

The threat actor turned GitHub’s infrastructure into a means of stealing credentials. Rather than relying on an external server to receive stolen data, the threat actor designed malicious GitHub Actions workflows to write sensitive information into execution logs and retrieve it directly from GitHub.

In environments where the malicious workflows executed, researchers observed a recurring sequence of events: workflow deployment, execution, log retrieval, and deletion of the workflow run. In some instances, the threat actor deleted evidence of the execution within seconds.

Historical threat hunting conducted for this research examined another aspect of the campaign: the timing of events leading up to the deployment of malicious workflows.

Analysis of historical GitHub activity identified 429 events across 359 repositories that matched characteristics of the Gheist campaign. Subsequent examination of historical code confirmed the presence of malicious workflows in 24 repositories.

A recurring temporal pattern emerged. In all 8 verified cases where both events could be recovered and matched, the creation of a branch and the subsequent push of malicious code occurred just 1 or 2 seconds apart.

How unusual is that? Developers and legitimate automation tools can perform these same actions just as quickly. A comparison against over 7,300 similar event sequences outside the identified campaign pattern found that approximately 4.7% occurred within the same 1-to-2-second interval.

![Branch creation followed by a malicious workflow push after one to two seconds in all eight verified, matched event pairs.](/assets/img/posts/time-as-a-signal/figure-3-gheist-temporal-signal.png)
*Image 3: Recurring 1-to-2-second interval between branch creation and the push of a malicious workflow in verified Gheist records.*

This temporal pattern gives threat hunters a practical way to narrow their search. Rather than inspecting thousands of repository changes indiscriminately, defenders can prioritize sequences of rapid activity that share distinctive branch naming patterns, suspicious workflow modifications, or other behavioral similarities.

The sequence of events also matters beyond the initial compromise. Defenders investigating a suspicious workflow should correlate its execution, subsequent log retrieval, and workflow run deletion with activity in cloud services accessible to that workflow. In Gheist, researchers observed GitHub workflows assuming AWS roles on branches created by the threat actor, providing an additional signal outside GitHub itself.

Recognizing the operational rhythm of an attack can help threat hunters identify related malicious activity beyond known indicators of compromise. A threat actor may change filenames, infrastructure, and malicious code while continuing to follow a familiar operational pattern.

## **Against the Clock**

*GhostAction: Detecting Attacks Before They Reach Their Full Scale*

First documented in September 2025, [GhostAction](https://blog.gitguardian.com/ghostaction-github-actions-supply-chain-attack-returns/) uses compromised GitHub credentials to introduce malicious workflows into repositories accessible to the compromised accounts. These workflows are designed to steal credentials that developers and organizations use to access software registries, cloud services, and other systems.

In October 2026, the threat actor expanded the malware’s capabilities to search for credentials in both the current source code and the history of previous code changes (Git history), including credentials developers may have removed months or years earlier.

On October 8, 2026, the threat actor initially deployed the updated malware to 160 victims identified in earlier waves of the campaign. Less than 30 minutes later, the threat actor began deploying the same malicious code across approximately 28,000 additional GitHub repositories.

![GhostAction expanded from 160 previously identified victims to approximately 28,000 additional repositories in under 30 minutes.](/assets/img/posts/time-as-a-signal/figure-4-ghostaction-rapid-expansion.png)
*Image 4: The interval between the start of 2 GhostAction malware deployment waves on October 8, 2026\.*

Separately, researchers [documented](https://socket.dev/blog/ghostaction-cloud-credentials) 2 compromised developer accounts introducing malicious workflows into 346 repositories in 2 distinct bursts, each lasting only minutes. The affected repositories included actively maintained software projects and projects that had seen no development activity for years.

The speed and scale of these deployments give defenders another signal to work with. Even without prior knowledge of malicious code, a developer account introducing the same workflow into hundreds of repositories within minutes, including long-dormant projects, presents an investigative lead. Examining the nature of those changes and how the activity compares with the account’s historical behavior can help defenders distinguish legitimate automation from malicious activity.

GhostAction also demonstrates the value of disrupting subsequent attack waves. The threat actor continued deploying malicious workflows on October 10 and 12, 2026\. By then, GitHub had implemented measures that prevented those workflows from executing.

Detecting the early stages of a rapidly expanding campaign can give defenders time to contain the compromise and protect repositories that the threat actor has yet to reach*.*

## **Busy Doing Nothing: Manufacturing Trust at Scale**

*Operation Muck and Load and the Hugging Face-to-GitHub Malware Lure Network*

When choosing between unfamiliar open source projects, a repository updated yesterday may inspire more confidence than one nobody has touched in years. Recent activity suggests that someone is maintaining the software, fixing bugs, and introducing improvements.

Threat actors exploit this perception. In July 2026, research into a malicious Go module exposed [Operation Muck and Load](https://k-reel.github.io/malicious-go-module-exposes-github-malware-lure-network), a malware distribution network spanning 222 GitHub repositories across 190 accounts.

The threat actor used GitHub Actions to simulate active software development. Automated workflows repeatedly modified files containing timestamps or logs and committed those changes to the repositories. The workflows specified a schedule of every minute, despite performing no actual software development, testing, or maintenance.

A prospective user visiting one of these repositories might interpret its recent activity as evidence of a project under active development. Examining the frequency and substance of those changes, however, tells a different story.

For threat hunters, unusually frequent commits that contribute nothing to the software warrant closer examination, particularly when seemingly unrelated accounts exhibit similar behavior across their repositories and share commit metadata or workflow configurations.

![Every-minute workflow schedules automate synthetic timestamp or log-file commits across 222 repositories and 190 accounts.](/assets/img/posts/time-as-a-signal/figure-5-muck-and-load-activity.png)
*Image 5: Operation Muck and Load used automated commits to simulate active software development across 222 repositories and 190 GitHub accounts.*

Time can also reveal how quickly threat actors build the infrastructure necessary to distribute malware.

In December 2026, researchers documented a malware distribution campaign spanning [Hugging Face and GitHub](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware). The threat actor used Hugging Face Spaces, environments typically used to showcase interactive applications and machine learning projects, to promote purported video game cheats and direct users to GitHub repositories associated with malicious downloads.

The campaign involved 3,501 Hugging Face Spaces and 1,559 GitHub repositories across 1,557 GitHub accounts.

The timing reveals several stages of the campaign:

* The GitHub accounts were registered approximately 2 weeks before the largest observed deployment wave.
* On November 29 \- 30, 2026, the threat actor published lure repositories over approximately 11 hours, averaging one new repository every 30 seconds.
* Researchers identified evidence of at least 3 deployment waves, suggesting that the threat actor repeatedly built and replaced parts of the malware distribution network.

Examining these temporal relationships gives defenders visibility into different stages of a campaign, from infrastructure preparation to deployment and subsequent replenishment.

A newly created repository advertising a video game cheat may attract little attention on its own. Hundreds of similarly aged accounts publishing repositories with comparable content within hours of one another present a much stronger investigative lead.

![About two weeks after 1,557 GitHub accounts registered, the main publication wave lasted approximately 11 hours, averaging one repository every 30 seconds.](/assets/img/posts/time-as-a-signal/figure-6-hugging-face-github-wave.png)
*Image 6: Approximately 2 weeks separated GitHub account registration from the largest observed deployment wave on November 29 \- 30, 2026, during which the threat actor published an average of one new lure repository every 30 seconds.*

## **Putting Time to Work**

*From Investigative Leads to Detection and Disruption*

Threat hunters do not always need a known malicious file, IP address, or compromised account to begin an investigation. Sometimes, the timing of seemingly ordinary events can tell defenders where to look before they know exactly what they are looking for.

The campaigns examined in this research illustrate several ways to use time as a signal:

* **Synchronization:** Are seemingly unrelated accounts performing similar actions at approximately the same time?
* **Cadence:** How frequently does an activity recur, and is that frequency consistent with the account’s or application’s historical behavior?
* **Sequencing:** Do particular actions repeatedly occur in the same order and within similar time intervals?
* **Velocity:** How quickly does suspicious activity spread across accounts, repositories, and platforms?

![Four temporal hunting signals: synchronization, cadence, sequencing, and velocity, correlated with content and context.](/assets/img/posts/time-as-a-signal/figure-7-temporal-signals.png)
*Image 7: 4 complementary temporal signals that defenders can combine with content and context to uncover coordinated malicious activity.*

The answers to these questions can help defenders prioritize investigative leads. Examining what changed, which accounts performed the actions, and how their behavior compares with historical activity can help establish whether those temporal relationships have security significance.

Defenders should also consider the timeliness and reliability of their telemetry. A detection that relies on events occurring seconds apart may provide little opportunity for early intervention if those events become available hours later. Preserving historical event records can also help reconstruct attacks after threat actors remove malicious code or delete other evidence of a compromise.

Threat hunters should use temporal relationships to identify additional accounts, repositories, and artifacts associated with suspicious activity. Detection engineers should compare these patterns against legitimate historical activity and develop detections that combine timing with content and context. Incident responders should use the timing and sequence of events to establish the scope of a compromise and identify opportunities to disrupt further malicious activity.

Threat actors use automation to operate faster and at greater scale than they could manually. That same automation can produce observable patterns that defenders can use to their advantage.

Time is a signal worth hunting for, alongside content and context. The sooner defenders recognize meaningful temporal patterns, the more opportunities they have to discover, track, and disrupt malicious campaigns.
