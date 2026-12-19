# Annotation Guidelines: Toxic Comment Labeling

Version 2 (after pilot). Changes from version 1 are listed at the end.

## 1. Goal

We want to know if a user comment on a news website should be flagged for moderation because it is toxic.
The labels will be used to train and evaluate our toxicity classifier (see Deliverable 1).

**Target concept:** a comment is *toxic* if it is rude, disrespectful or hostile towards a person or a group,
in a way that would likely make people want to leave the discussion.

**Question shown to the annotator:** *Is this comment toxic?*

## 2. Annotation unit

One comment. The comment is shown on its own, without the article or earlier comments.
We judge only the text that is shown.

## 3. Labels

### Main label (required, one choice)

| Label | Definition |
|---|---|
| **Toxic** | The comment attacks, insults, threatens or demeans a person or a group, or uses hostile language aimed at someone. |
| **Not toxic** | The comment may be critical, negative, sarcastic or emotional, but it does not attack or demean anyone. |
| **Can't decide** | Only if the comment cannot be judged from the text alone (for example it clearly refers to something we cannot see, or it is not understandable). Not for "difficult" comments: in that case choose the best label and mark confidence as "Not sure". |

### Type of toxicity (only if Toxic, one or more)

| Type | Use when |
|---|---|
| Insult | Calls a person or group names, mocks their intelligence or character |
| Identity attack | Negative or hateful statement about a group based on religion, ethnicity, nationality, gender, sexual orientation, disability, etc. Political views are not an identity group. |
| Threat | Wishes or announces harm to someone |
| Obscene / profane | Swearing or sexual language used aggressively or aimed at someone |
| Other | Toxic, but none of the above fits |

### Confidence (required)

* **Sure**: we are confident in the main label.
* **Not sure**: we picked the label we think fits best, but another reading is possible.

### Note (optional)

A short reason, mainly for unsure or "Can't decide" cases. This helps us later when we look at disagreements.

## 4. Decision rules

1. **Criticism vs. attack.** Criticising an idea, a policy, an article or a decision is *Not toxic*, even if it is harsh.
   Attacking the *person* who holds it is *Toxic*.
2. **Profanity.** A swear word on its own does not make a comment toxic. It becomes *Toxic* if it is aimed at a person
   or group, or used to express hostility towards them.
3. **Groups.** Generalising, demeaning statements about a whole group of people (based on identity, including nationality) are *Toxic*
   (type: Identity attack), even without swear words. Political groups (for example "the left") are not identity groups; attacks on them are judged as Insult or Other.
4. **Politicians and public figures.** The same rules apply. Criticising what they do is *Not toxic*; name-calling and
   insults are *Toxic*.
5. **Sarcasm.** Judge what the comment actually means. Sarcasm that mocks or demeans a person is *Toxic*;
   sarcasm about an idea or situation is *Not toxic*.
6. **Quoting or reporting.** If the comment quotes or reports a toxic statement in order to discuss or criticise it,
   it is *Not toxic*.
7. **Mixed comments.** If any part of the comment is toxic according to these rules, label the whole comment *Toxic*.
8. **No guessing about the author.** Do not judge who the writer probably is or what they "really" think. Only the text counts.

## 5. Examples

These examples are written by us to explain the rules; they are not from the dataset.

| Comment | Label | Why |
|---|---|---|
| "This policy will cost taxpayers millions and help nobody." | Not toxic | Harsh criticism of a policy, nobody is attacked (rule 1) |
| "Anyone who supports this policy is a complete idiot." | Toxic (Insult) | Attacks the people, not the policy (rule 1) |
| "What a damn mess this council has made." | Not toxic | Swearing, but about a situation, not aimed at a person (rule 2) |
| "Shut up, you stupid clown." | Toxic (Insult) | Name-calling aimed at a person |
| "People from that country are all criminals." | Toxic (Identity attack) | Demeaning generalisation about a group (rule 3) |
| "The senator said 'they are all criminals', which is a disgusting thing to say." | Not toxic | Quotes the statement in order to criticise it (rule 6) |
| "Great job, genius. Maybe read the article next time." | Toxic (Insult), Not sure | Sarcasm that mocks the person (rule 5), but mild |
| "Exactly what he said above." | Can't decide | Refers to a comment we cannot see |

## 6. Annotator well-being

Some comments contain insults, hate or threats. To limit exposure:
* the sample is small (about 30 comments per person);
* each person can pause at any time and label in short sessions;
* if a comment is upsetting, it can be skipped and we discuss it afterwards.

## 7. Process

1. **Pilot:** both of us label the same 6 pilot comments independently, then compare and discuss.
2. **Revise:** we update these guidelines where the pilot showed unclear rules (see changelog).
3. **Main round:** each of us labels the 30 sample comments **independently**, in our own Label Studio instance,
   without discussing the comments and without seeing the dataset's labels.
4. **Adjudication:** after both exports are done, we go through every comment where our main labels differ and agree on
   a final label together. The result is stored in `data/adjudication.csv`.

## 8. Changelog

**Version 1 → Version 2 (after pilot)**

* In the pilot we used "Can't decide" for a comment that was understandable but hard to judge. We clarified in section 3 that "Can't decide" is only for missing context; for hard cases we choose the best label and mark "Not sure".
* One comment quoted the words "racist" and "white supremacist" as labels other people use. We first reacted to the words themselves; we added to rule 6 that quoted or mentioned words alone do not make a comment toxic.
* We were unsure whether political groups ("the left") count for "Identity attack". We clarified that identity attack covers religion, ethnicity, gender, sexual orientation, disability, nationality and similar, but not political views.
