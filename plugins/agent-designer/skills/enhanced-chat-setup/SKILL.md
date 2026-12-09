---
name: enhanced-chat-setup
description: Help an admin set up and customize the customer chat window for an Agentforce agent - Salesforce Enhanced Chat (Messaging for In-App and Web) - when the Agent Designer steps out for it. Covers the Embedded Service deployment, branding (every colour, font, size, image), custom header / pre-chat / message-bubble components and theming the standard parts, the pre-chat form and choice lists, conversation features, automated messages, the messaging channel (routing flow, queue, custom parameters, keywords), site snippet / CSP / CORS, the people side (Omni-Channel, licenses, statuses) and the console. Use when a Designer result carries step_out with skill enhanced-chat-setup, or the user asks "set up the chat window", "brand the chat", "change the pre-chat form", "customers can't open the chat", "agents can't see the chat".
---

# Enhanced Chat setup — the step-out guide

The Agent Designer wires the agent, the hand-off flow, the routing flow and the messaging channel. It does
**not** create the chat window (the Embedded Service deployment), its branding, or the website it sits on:
those are the org's own choices, so it stops and steps out. You help the admin here, then hand back with
`resume`. Never claim a setting was applied that you did not see applied.

**Ask, never default.** Every look-and-feel and channel choice below is the customer's. Do not copy
another customer's colours, fields, reasons or wording. Ask; offer the platform default as one option.

## How changes take effect (read first)
- **Deployment changes** (branding, custom components, pre-chat form, conversation options) need the
  deployment **republished** (Setup → Embedded Service Deployments → the deployment → Publish).
  Channel changes do **not**.
- Test in a **fresh private/incognito window**: the browser resumes the previous conversation and skips
  the pre-chat form.
- The deployment itself is created in **Setup**: deploying an `EmbeddedServiceConfig` by metadata fails on
  a required hosting `site` that only the Setup wizard creates. Create in Setup, then retrieve and commit.
- A fresh **retrieve** of `EmbeddedServiceConfig` can drop required channel booleans. Merge into the
  committed file; never overwrite it.

## 1. The deployment (Setup → Embedded Service Deployments → New → Messaging for In-App and Web → Web)
Metadata: `EmbeddedServiceConfig` (`deploymentFeature` EmbeddedMessaging, `deploymentType` Web).
Ask: the deployment name; the **messaging channel** it serves (the Designer created it, usually
`<Channel>`); whether guests are allowed (`areGuestUsersAllowed`), terms & conditions
(`isTermsAndConditionsEnabled` / `…Required`), `shouldHideAuthDialog`.

## 2. Branding — `BrandingSet` (Setup: deployment → Branding)
One property each (`brandingSetProperty` name → value). Ask for the customer's palette and font.
| Group | Properties |
|---|---|
| Window | `width`, `height`, `baseFontSize` (Small/Medium/Large), `font` |
| Header | `headerBackground`, `headerForeground` |
| Body / text | `conversationBodyBackground`, `primaryText`, `secondaryText`, `alert` |
| Agent messages | `agentMessageBackground`, `agentMessageText`, `agentMessageLink` |
| Customer messages | `userMessageBackground`, `userMessageText`, `userMessageLink` |
| Buttons / input | `primaryButtonBackground`, `primaryButtonText`, `chatButton`, `inputFooterButton`, `inputOutline` |
| Citations | `citationsBackground`, `citationsText` |
| Invitations | `invitationText`, `invitationDismissalButton` |
| Images | `logoImage`, `avatarImage`, `botImage`, `fabImage`, `voiceButtonImage` (static resources or uploaded images) |
Colours are hex (`#RRGGBB`). Check contrast (text vs background) before saving.

## 3. Custom components (Lightning Web Components)
Registered on the deployment (`embeddedServiceCustomComponents`: `componentBundleType`
LightningComponentBundle, `customComponent`, `customComponentType`). The LWC's `js-meta.xml` target decides
which slot it fills:
| Slot (`customComponentType`) | LWC target | Replaces |
|---|---|---|
| `MIAW_Header` | `lightningSnapin__MessagingHeader` | the window header (logo, title, close/minimize) |
| `MIAW_Prechat` | `lightningSnapin__MessagingPreChat` | the pre-chat form |
| text bubble | `lightningSnapin__MessagingTextMessageBubble` | how a text message renders |
- **Pre-chat LWC** submits by firing `prechatsubmit` with `{ detail: { value: { <ParamName>: value, … } } }`
  — the keys are the channel's custom parameter names. It runs in a **sandboxed iframe without
  allow-forms**: a `<form>` / `type="submit"` is silently blocked. Use a plain button with an onclick.
- **Theming parts that have no slot** (bubbles, answer-choice buttons, avatar initials, input box, font):
  a small **light-DOM** LWC (`static renderMode = "light"`, renders nothing) placed inside the custom
  header; its stylesheet is unscoped and reaches the standard chat elements. Class names are the
  platform's, not a contract — re-check after each Salesforce release.
- Any component change needs a **republish**.

## 4. Pre-chat form (`embeddedServiceForms`, `displayContext` Conversation)
Per field (`embeddedServiceFormFields`): `formField` (must match a channel custom parameter),
`formFieldType` (Text / ChoiceList / …), `displayOrder`, `isRequired`, `isHidden`,
`messagingChannelParameterType` Custom.
- Setup's "Add pre-chat field" has saved fields as **hidden + optional**. Fix `isHidden` / `isRequired` /
  `displayOrder` in metadata and republish.
- **Choice list** (a picklist of reasons): metadata dir `ChoiceList`, elements `choiceListValue`
  (`valueName`, `order`, `isDefaultValue`; no label element). The form field links with
  `<choiceList>Name</choiceList>` + `formFieldType` ChoiceList. Each reason the Designer maps to a task
  must be one of these values.
- **Hidden pre-chat** (values the website passes, not the customer): a hidden form field, set from the
  page with the bootstrap `prechatAPI` before the chat starts.
- Ask which details to collect and which are required. Collect only what the agent or the person
  taking over needs.

## 5. Conversation features (`embeddedServiceMessagingChannel` on the deployment)
`shouldShowTypingIndicators`, `shouldShowDeliveryReceipts`, `shouldShowReadReceipts`,
`shouldShowEmojiSelection`, `shouldStartNewLineOnEnter`, `shouldShowAgentforceTagline`,
launcher display `fabDisplayModeForWeb` / `fabDisplayModeForMobileWeb` (e.g. IconAndLabel), invitations
`isInvitationEnabled`, `isChatInvitationCustomizable`, `isSendInvtAllowedAfterAccept/Reject`, `isEnabled`.
These booleans are **required** on deploy even when unchanged.

## 6. Automated messages
- Channel `automatedResponses` (`type` e.g. OptOutConfirmation, HelpResponse; `language`; `response`).
- Messages such as "are you still there?", chat ended, re-routed: `ConversationMessageDefinition`
  (`type` AutoResponse, `constants` Title + `messageLayouts` text, `language`). Inactivity timing is set
  on the messaging settings / channel in Setup — ask the customer's wait and close times.
- The Designer's channel ships English opt-out/help keywords and replies as a starting point. Ask for the
  customer's wording and languages and change them; add a `messagingKeywords` / `automatedResponses`
  block per language.

## 7. Messaging channel (`MessagingChannel`, type EmbeddedMessaging) — the Designer creates it
`sessionHandlerType` Flow, `sessionHandlerFlow` (the routing flow: chat → agent, fallback → queue),
`sessionHandlerQueue`, `customParameters` (`name`, `externalParameterName`, `parameterDataType`,
`maxLength`, `actionParameterMappings.actionParameterName` = the routing flow input variable),
`messagingKeywords`. The **channel is inactive until a deployment that serves it is published.**
The agent's hand-off route type is set from how the customer routes to people (Omni-Channel flow today).
If they don't use Omni-Channel, the Designer builds no hand-off. Never invent one.

## 8. The website
- Setup → the deployment → **Code Snippet**: paste on every page that should show the chat (before
  `</body>`). Ask who can publish to the site; the agent builders never edit the customer's website.
- **CORS** (Setup → CORS) allowlist for the site origin, if the site calls Salesforce APIs.
- **Trusted URLs (CSP)** (`CspTrustedSite`) for any site the agent links to or loads images from —
  Agentforce blocks links to untrusted URLs. Grant the narrowest directive (e.g. image only).
- Client API (`embeddedservice_bootstrap`): settings such as language, `prechatAPI` for hidden
  fields, `utilAPI` to open/close or send, and lifecycle events. Use only what the customer's page needs.

## 9. The people side (only if chats hand off to people)
- Each person who takes chats needs the **Enhanced Chat User** permission set license
  (`EmbeddedServiceMessagingUserPsl`) **and** the Enhanced Chat User permission set (grants
  EmbeddedMessagingAgent). The older Messaging User license (SMS/WhatsApp) is **not** enough.
- Omni-Channel: a queue with members, a routing configuration, and a presence status for **messaging**
  (e.g. "Available - Messaging") granted to them. Statuses for the old Chat channel offer no messaging
  work. Re-deploying a permission set can drop an Apex-granted presence-status access — re-check it.
- The messaging session record page needs the **Enhanced Conversation** component; the old Conversation
  component shows a blank panel for Enhanced Chat.
- Keep Omni-Channel open in one tab/app only. Closing an active messaging tab ends the customer's chat.
- The agent's run-as user needs read access to every pre-chat field saved on the messaging session.

## 10. Prove it (watch it, don't infer)
Fresh private window → open chat → fill pre-chat → the agent answers → ask for a person → it reaches the
queue/person with the pre-chat details. Check the messaging session record has the pre-chat values.
An empty `ConversationEntry` list is normal for Enhanced Chat and proves nothing.

## Handing back
Tell the user plainly what is live, what is still theirs (publishing the site snippet, licenses), then
call the step_out's `resume.tool` with the same design id. The Designer re-checks the deployment itself.
