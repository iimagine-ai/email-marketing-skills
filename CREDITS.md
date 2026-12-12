# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### Email A/B testing

Built from:

- [email-subject-line-optimizer by OneWave-AI](https://github.com/OneWave-AI/claude-skills/blob/main/email-subject-line-optimizer/SKILL.md) (MIT)
- [email-marketing by aAAaqwq](https://github.com/aAAaqwq/AGI-Super-Team/blob/main/skills/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Measures clicks and conversions, never opens, because mail apps can record opens nobody made
- Works out the recipients each version needs from the baseline click rate, with a table, before the test starts
- Writes the winner rule in numbers before the send and refuses to call a result that is too small
- Sends the winner to the rest of the list only after a fixed wait, and only when the owner approves

### Email abandoned cart sequence

Built from:

- [abandoned-cart-sequence by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/abandoned-cart-sequence/SKILL.md) (MIT)
- [email-sequences by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/email-sequences/SKILL.md) (MIT)

What IIMAGINE added:

- Limits the sequence to three emails with timing from the owner's checkout data, so it helps without nagging
- Offers an incentive only after a margin table says the business can afford it, and only in the last email
- Checks whether a cart reminder counts as marketing in the owner's countries and sends only to people with the right consent
- Stops for a completed order, an out-of-stock item or a complaint

### Email compliance

Built from:

- [14-email-marketing-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/14-email-marketing-global/SKILL.md) (MIT)
- [postmark-email-best-practices by ActiveCampaign](https://github.com/ActiveCampaign/postmark-skills/blob/main/postmark-email-best-practices/SKILL.md) (MIT)

What IIMAGINE added:

- Checks by country, using the US, UK, EU and Canada rules the pack has verified, and says where its facts stop
- Asks for the evidence of consent (who, when, how, what was said), not only a yes
- Checks that opt-outs are honored and kept on a suppression list
- States plainly where the agent cannot decide and a lawyer must

### Email deliverability and authentication

Built from:

- [email-deliverability by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/email-deliverability/SKILL.md) (MIT)
- [email-marketing by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/channels/owned/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Sorts the requirements by sender size, so a small sender is not told to meet rules that apply from 5,000 messages a day
- Reads the spam rate against Google's two lines (0.10% to stay under, 0.30% never to reach)
- Separates problems the owner fixes (list, content, volume) from problems the email provider or a technical person fixes (records and keys)
- Never asks for private keys or passwords; records are read as public text only

### Email design and templates

Built from:

- [form-email by tonone-ai](https://github.com/tonone-ai/tonone/blob/main/bundle/full-team/skills/form-email/SKILL.md) (MIT)
- [email-html-mjml by framix-team](https://github.com/framix-team/skill-email-html-mjml/blob/master/email-html-mjml/SKILL.md) (MIT)

What IIMAGINE added:

- Designs for the phone first and keeps the action in the first screen
- Makes the email work with images off, with alt text and live text instead of text baked into pictures
- Names the touch-target size from the access rule and the checks to run on a draft
- Limits the template set to the few the program really needs

### Email copywriting

Built from:

- [copywriting by Humblytics](https://github.com/Humblytics/humblytics-marketing-skills/blob/main/skills/copywriting/SKILL.md) (MIT)
- [ziggy-copywriter by Helpercraft](https://github.com/Helpercraft/helpercraft/blob/main/tests/fixtures/big-team/helpers/ziggy-copywriter/SKILL.md) (MIT)

What IIMAGINE added:

- Writes for one reader with one goal and one link, so the email can be judged on one result
- Puts the point and the action in the first screen on a phone, where most email is read
- Backs every claim with a source and refuses invented urgency
- Offers two openings to test and a plain-text version, which helps delivery and access

### Email list building and opt-in

Built from:

- [lead-magnet by MoizIbnYousaf](https://github.com/MoizIbnYousaf/marketing-cli/blob/main/skills/lead-magnet/SKILL.md) (MIT)
- [squeeze-page-builder by Affitor](https://github.com/Affitor/affiliate-skills/blob/main/skills/landing/squeeze-page-builder/SKILL.md) (MIT)

What IIMAGINE added:

- Requires an active, unbundled opt-in with the promise written next to the button, and forbids pre-ticked boxes
- Confirms each address before the first send, the practice Google names for engaged lists
- Records who, when, how and what was said for every sign-up, the evidence regulators ask for
- Chooses an incentive the owner can deliver and checks it attracts the right people, not only many people

### Email newsletter plan

Built from:

- [content-strategy by matteotitta](https://github.com/matteotitta/genesys-skills/blob/main/skills/content-strategy/SKILL.md) (MIT)
- [content-strategist by Humblytics](https://github.com/Humblytics/humblytics-marketing-skills/blob/main/skills/content-strategist/SKILL.md) (MIT)

What IIMAGINE added:

- Sets the rhythm from the owner's real hours, so the newsletter is still going in a year
- Builds the calendar from material the owner already has (customer questions, work, news), not from invented topics
- Gives every issue one main idea and one action, and a fixed layout so writing is quick
- Names the metrics to judge it by (clicks, replies) and when to stop or change it

### Email newsletter writing

Built from:

- [newsletter by matteotitta](https://github.com/matteotitta/genesys-skills/blob/main/skills/newsletter/SKILL.md) (MIT)
- [email-newsletter-pro by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/email-newsletter-pro/SKILL.md) (MIT)

What IIMAGINE added:

- Builds the issue around one main idea taken from the plan and the owner's real material, never from invented news
- Caps length and sections so the issue is quick to read on a phone
- Checks every claim, date and number against the owner's source before the draft is shown
- Ends with a read-aloud check and a footer check

### Email post-purchase and review requests

Built from:

- [post-purchase-sequence by coleschaffer](https://github.com/coleschaffer/copywritingskills-rmbc/blob/main/skills/post-purchase-sequence/SKILL.md) (MIT)
- [ecommerce-email-marketing-builder by nexscope-ai](https://github.com/nexscope-ai/eCommerce-Skills/blob/main/ecommerce-email-marketing-builder/SKILL.md) (MIT)

What IIMAGINE added:

- Keeps the order confirmation free of promotions and treats later emails as marketing with their own consent check
- Asks every buyer for a review, not only the happy ones, and never offers anything for a positive review
- Times the review request from delivery, not from the order, so the buyer has used the product
- Holds the follow-up offer back for buyers with an open support problem

### Email promotional campaign

Built from:

- [email-creative-builder by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/email/engage/email-creative-builder/SKILL.md) (Apache-2.0)
- [email-marketing by aAAaqwq](https://github.com/aAAaqwq/AGI-Super-Team/blob/main/skills/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Checks the discount against margin with a table before the offer is announced
- Uses only real deadlines and real stock, so urgency is honest
- Sets different send counts for engaged and unengaged people and staggers a big send, because mailbox providers react to sudden volume spikes
- Stops the campaign for anyone who has bought

### Email reporting and list health

Built from:

- [klaviyo-email-deliverability-check by coupler-io](https://github.com/coupler-io/skills/blob/main/ecommerce/klaviyo/klaviyo-email-deliverability-check/SKILL.md) (MIT)
- [email-marketing by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/channels/owned/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Reports clicks, conversions and revenue per 1,000 messages and never uses open rate as a success number
- Compares with the previous month and the 90-day average, and flags only changes at the named size
- Reports list health (growth, engaged share, inactive share) next to results, so a good month built on a shrinking list is visible
- Sends each flag to the skill that owns the fix

### Email segmentation

Built from:

- [list-segment-builder by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/email/setup/list-segment-builder/SKILL.md) (Apache-2.0)
- [win-back-campaign by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/win-back-campaign/SKILL.md) (MIT)

What IIMAGINE added:

- Keeps the number of segments small and gives each a different reason to receive a different message
- Defines engaged and unengaged people by clicks, not opens, so Apple's image loading does not mislead
- Sets a suppression list first: unsubscribed, bounced, complained and unconsented addresses never get marketing
- Sets a priority order so a person is in one segment at a time

### Email send time and frequency

Built from:

- [email-sequence-designer by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/email/nurture/email-sequence-designer/SKILL.md) (Apache-2.0)
- [email-marketing by aAAaqwq](https://github.com/aAAaqwq/AGI-Super-Team/blob/main/skills/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Reads best times from clicks per 1,000 messages in the owner's own data, not from a generic claim
- Sets a weekly cap across all programs so a person is not hit by a newsletter, a promotion and a cart reminder in one day
- Lowers frequency by rule when unsubscribes or complaints cross named lines
- Sends at a steady rate, in line with Google's advice against bursts

### Email strategy and goals

Built from:

- [email-marketing by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/channels/owned/email-marketing/SKILL.md) (MIT)
- [14-email-marketing-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/14-email-marketing-global/SKILL.md) (MIT)

What IIMAGINE added:

- Starts from the owner's last 90 days and states the goal as revenue or leads per recipient, not as a vague aim
- Ranks the email programs (welcome, cart, post-purchase, newsletter, promotion, win-back) by who they reach and when, so the first three are chosen by rule
- Names the metrics to judge by (clicks, conversions, revenue, unsubscribes, complaints) and refuses open rate as a success measure
- Checks consent and the sender setup before any program is planned

### Email subject lines and preheaders

Built from:

- [subject-line-lab by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/email/engage/subject-line-lab/SKILL.md) (Apache-2.0)
- [email-subject-lines by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/email-subject-lines/SKILL.md) (MIT)

What IIMAGINE added:

- Writes five styles and marks each as clear, benefit, proof, question or curiosity-with-payoff, so a later test compares real differences
- Checks each line against the email body so the subject never promises what the email does not deliver
- Rejects deceptive wording (fake replies, fake urgency) which the law and mailbox providers punish
- Pairs each subject with preview text that adds a fact instead of repeating the subject

### Email welcome sequence

Built from:

- [email-drip-sequence by Affitor](https://github.com/Affitor/affiliate-skills/blob/main/skills/distribution/email-drip-sequence/SKILL.md) (MIT)
- [email-sequences by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/email-sequences/SKILL.md) (MIT)
- [emails by bestagentkits](https://github.com/bestagentkits/agency-skills/blob/main/skills/marketing-skills/emails/SKILL.md) (MIT)

What IIMAGINE added:

- Gives every email one goal and one action, and lists them with a send day so the sequence can be checked at a glance
- Stops the sequence for anyone who buys or books, so a buyer never gets the pitch again
- Delivers what the sign-up promised in the first email, the one with the highest engagement
- Writes the footer duties (who sends it, address, unsubscribe) into every email

### Email win-back sequence

Built from:

- [win-back-campaign by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/win-back-campaign/SKILL.md) (MIT)
- [email-lifecycle by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/marketing/email-lifecycle/SKILL.md) (MIT)

What IIMAGINE added:

- Defines lapsed by the owner's own buying or click gap, not by a fixed guess
- Ends with a stop rule: people who ignore the last email stop receiving marketing, which protects sender reputation
- Checks any incentive against margin before it is offered
- Uses clicks, not opens, to decide who responded

### Start a welcome sequence

Built from:

- [email-drip-sequence by Affitor](https://github.com/Affitor/affiliate-skills/blob/main/skills/distribution/email-drip-sequence/SKILL.md) (MIT)
- [email-sequences by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/email-sequences/SKILL.md) (MIT)

What IIMAGINE added:

- Checks sending setup and consent before any email is built, so the sequence does not damage the sender's reputation
- Plans the stop rule for buyers before the first email is written
- Hands the build to a person only after the owner has approved the final drafts
- Sets the 30-day review and the numbers to read

### Monthly email list health review

Built from:

- [klaviyo-email-deliverability-check by coupler-io](https://github.com/coupler-io/skills/blob/main/ecommerce/klaviyo/klaviyo-email-deliverability-check/SKILL.md) (MIT)
- [email-marketing by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/channels/owned/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Starts from the report and runs the other checks only for the lines that were flagged
- Judges by clicks and revenue, not opens
- Keeps one priority for next month, with an owner and a date
- Records what was approved so next month can judge it

### Run an email promotion

Built from:

- [email-creative-builder by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/email/engage/email-creative-builder/SKILL.md) (Apache-2.0)
- [email-marketing by aAAaqwq](https://github.com/aAAaqwq/AGI-Super-Team/blob/main/skills/email-marketing/SKILL.md) (MIT)

What IIMAGINE added:

- Checks the discount against margin and the dates against reality before any copy is written
- Tests a subject only when the list is big enough for the test rule
- Sends the owner each email for approval, with its audience and time
- Stops the campaign for buyers and when stock runs out

### Weekly newsletter

Built from:

- [newsletter by matteotitta](https://github.com/matteotitta/genesys-skills/blob/main/skills/newsletter/SKILL.md) (MIT)
- [email-newsletter-pro by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/email-newsletter-pro/SKILL.md) (MIT)

What IIMAGINE added:

- Plans only when the calendar is short, so the routine is one short pass most weeks
- Sends every issue through the same approval, with the footer check inside the writing step
- Records what was sent and its clicks so the next plan can use them
- Keeps one idea and one action in each issue

### Win back lapsed customers

Built from:

- [win-back-campaign by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/win-back-campaign/SKILL.md) (MIT)
- [email-lifecycle by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/marketing/email-lifecycle/SKILL.md) (MIT)

What IIMAGINE added:

- Defines the group from the owner's own gap and removes anyone without consent first
- Ends the sequence with a stop rule for people who stay silent
- Checks any incentive against margin before it is offered
- Reads clicks and purchases, not opens, to say who came back
