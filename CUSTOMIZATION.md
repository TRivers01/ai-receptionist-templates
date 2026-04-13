# Customization Guide

> How to adapt these AI receptionist templates for any industry, business size, or voice AI platform.

---

## Table of Contents

1. [Quick Start: Adapt an Existing Template](#quick-start-adapt-an-existing-template)
2. [Building a Template for a New Industry](#building-a-template-for-a-new-industry)
3. [Personality and Tone Tuning](#personality-and-tone-tuning)
4. [Adding Multilingual Support](#adding-multilingual-support)
5. [Integrating Knowledge Bases](#integrating-knowledge-bases)
6. [Function Call Design](#function-call-design)
7. [Testing and Iteration](#testing-and-iteration)
8. [Platform-Specific Notes](#platform-specific-notes)

---

## Quick Start: Adapt an Existing Template

The fastest path is to pick the closest industry template and modify it.

### Step 1: Replace Placeholders

Every template uses `{{double_brace}}` placeholders. Find and replace all of them:

```
{{business_name}}       --> Your client's business name
{{business_address}}    --> Physical address
{{business_phone}}      --> Main phone number
{{business_hours}}      --> Operating hours
{{agent_name}}          --> Name for the AI receptionist
{{website_url}}         --> Business website
{{booking_link}}        --> Online booking URL (Cal.com, Calendly, etc.)
```

### Step 2: Update the Service Menu

Replace the service table with your client's actual services:

```
| Service Name | Duration | Notes |
|---|---|---|
| Initial Consultation | 30 min | Free |
| Standard Service | 60 min | $X |
| Premium Service | 90 min | $X |
```

### Step 3: Adjust Intake Questions

Keep only the questions relevant to the business. Remove insurance verification for businesses that don't need it. Add questions specific to the industry.

### Step 4: Update Rules and Guardrails

Every industry has different compliance requirements. Make sure the guardrails reflect:
- What the receptionist should never say
- What requires a human handoff
- Legal or regulatory disclaimers
- Emergency protocols

### Step 5: Test with Real Scenarios

Call the agent and walk through 10+ different scenarios:
- Happy path (simple booking)
- Edge cases (no availability, unknown service, emotional caller)
- Emergencies
- After-hours calls
- Callers who want to speak to a human

---

## Building a Template for a New Industry

If none of the existing templates fit, build one from scratch using this structure:

### Template Structure

```
1. AGENT IDENTITY
   - Name, role, business affiliation
   - One-line description of what the agent does

2. PERSONALITY & VOICE
   - 5-7 personality traits
   - Tone guidance (formal vs. casual, energetic vs. calm)
   - What the agent should NEVER sound like

3. BUSINESS INFORMATION
   - All {{placeholders}} for business details
   - Service area, hours, special notes

4. CONVERSATION PHASES
   Phase 1: Greeting
   Phase 2: Caller Identification (new vs. returning)
   Phase 3: Needs Assessment (what do they want?)
   Phase 4: Industry-Specific Intake (questions unique to this business)
   Phase 5: Scheduling / Booking
   Phase 6: Edge Cases & Escalation
   Phase 7: Closing

5. EMERGENCY HANDLING
   - What counts as an emergency in this industry
   - When to call 911 vs. when to escalate to staff

6. COMMON QUESTIONS & ANSWERS
   - Top 10 questions callers ask
   - Scripted responses for each

7. RULES & GUARDRAILS
   - 10 rules the agent must follow
   - What it must NEVER do

8. DATA COLLECTION SCHEMA
   - Every field the agent should capture
   - Which are required vs. optional

9. POST-CALL AUTOMATION TRIGGERS
   - What happens after each call type
   - Webhook events for n8n/Make/Zapier
```

### Industry Research Checklist

Before writing a template, answer these questions:

- What are the top 5 reasons people call this type of business?
- What information does the business need from every caller?
- What are the compliance or legal requirements? (HIPAA, Fair Housing, etc.)
- What constitutes an emergency in this industry?
- What questions should the receptionist never answer?
- What is the typical booking flow?
- Are there different service tiers or provider types to match?
- What are the most common caller complaints or frustrations?
- What does a great receptionist experience look like in this industry?

---

## Personality and Tone Tuning

The personality section is one of the most impactful parts of the template. Small changes here dramatically affect how the agent sounds.

### Tone Spectrum

| Setting | Sounds Like | Best For |
|---|---|---|
| Ultra-formal | "Good afternoon. How may I direct your call?" | Law firms, financial services |
| Professional | "Thank you for calling. How can I help?" | Medical, dental, corporate |
| Friendly-professional | "Hi there! How can I help you today?" | Salons, fitness, real estate |
| Casual | "Hey! What can I do for you?" | Casual dining, retail, creative agencies |

### Effective Personality Traits

Instead of vague traits like "nice," use specific behavioral instructions:

| Vague | Specific |
|---|---|
| "Be nice" | "Mirror the caller's energy -- calm for stressed callers, upbeat for excited ones" |
| "Be professional" | "Use complete sentences, avoid slang, address callers by name" |
| "Be helpful" | "Always offer an alternative when the first option doesn't work" |
| "Be empathetic" | "Acknowledge the caller's situation before moving to solutions" |

### Voice Speed and Pacing

Add explicit pacing instructions if needed:

```
- Speak at a moderate pace -- not rushed, not slow
- Pause briefly after important information (dates, times, addresses)
- For emotional callers: slow down and give them space to speak
- For business callers: be efficient and get to the point quickly
```

---

## Adding Multilingual Support

To add multilingual capability, add this section to the system prompt:

```
===========================
LANGUAGE HANDLING
===========================

If the caller speaks a language other than English:
- If you can communicate in their language, switch to it immediately
- Greet them in their language and continue the conversation
- Capture all data in English for the CRM, but communicate in their preferred language
- If you cannot communicate in their language: "I apologize, I'm not able to assist in [language] right now. Let me connect you with someone who can help."

Supported languages: {{supported_languages}}
```

For Vapi specifically, you can configure the transcriber to detect language automatically.

---

## Integrating Knowledge Bases

For businesses with complex service menus, pricing, or policies, connect a knowledge base rather than putting everything in the system prompt.

### When to Use a Knowledge Base vs. System Prompt

| Use System Prompt | Use Knowledge Base |
|---|---|
| Core personality and behavior | Detailed pricing tables |
| Conversation flow structure | Service descriptions (50+ items) |
| Rules and guardrails | FAQ answers (20+ questions) |
| Emergency protocols | Policy documents |
| Data collection schema | Staff bios and specialties |

### Knowledge Base Integration

**Vapi:** Upload documents to the assistant's knowledge base or connect via a custom tool.

**Retell AI:** Use the knowledge base feature in the agent settings.

**ElevenLabs:** Add to the agent's knowledge section.

**Custom builds:** Use RAG (Retrieval Augmented Generation) to query a vector database.

---

## Function Call Design

Every template assumes two core functions. Here's how to design them for any industry.

### checkAvailability

Purpose: Look up open time slots on the calendar.

```json
{
  "name": "checkAvailability",
  "parameters": {
    "appointmentType": "string (maps to a Cal.com event type)",
    "preferredDate": "YYYY-MM-DD",
    "preferredTimeOfDay": "morning | afternoon | evening | any",
    "provider": "string (optional -- specific staff member)"
  }
}
```

### bookAppointment

Purpose: Create a confirmed booking.

```json
{
  "name": "bookAppointment",
  "parameters": {
    "callerName": "string",
    "callerPhone": "string",
    "callerEmail": "string (optional)",
    "appointmentType": "string",
    "dateTime": "ISO 8601 string",
    "provider": "string (optional)",
    "notes": "string (optional)"
  }
}
```

### Adding Custom Functions

For industry-specific needs:

| Industry | Custom Function | Purpose |
|---|---|---|
| HVAC | `dispatchTechnician` | Emergency same-day dispatch |
| Legal | `checkConflict` | Preliminary conflict screening |
| Real Estate | `getPropertyDetails` | Pull listing info by address |
| Salon | `checkWaitlist` | Check for walk-in availability |
| Gym | `issueGuestPass` | Generate a digital trial pass |
| Dental | `verifyInsurance` | Check insurance coverage |

---

## Testing and Iteration

### Test Script Template

For each template, test these 10 scenarios:

1. **Happy path** -- Standard booking from start to finish
2. **New caller** -- Full intake with all required fields
3. **Returning caller** -- Quick identification and booking
4. **No availability** -- Agent offers alternatives gracefully
5. **Emergency** -- Correct triage and escalation
6. **After-hours call** -- Appropriate greeting and handling
7. **Wants to speak to a human** -- Smooth handoff
8. **Vague request** -- Agent asks clarifying questions
9. **Emotional caller** -- Empathy and patience
10. **Rapid-fire questions** -- Agent handles without losing track

### Common Issues and Fixes

| Issue | Fix |
|---|---|
| Agent is too verbose | Add "Keep responses to 2-3 sentences" to personality |
| Agent sounds robotic | Add "Use contractions and natural phrasing" |
| Agent gives medical/legal advice | Strengthen guardrails section |
| Agent makes up availability | Add "NEVER fabricate availability" to rules |
| Agent doesn't collect all info | Make data collection schema more explicit |
| Agent doesn't handle interruptions | Add "If interrupted, let the caller finish before responding" |

---

## Platform-Specific Notes

### Vapi
- System prompt goes in the assistant's `model.messages[0].content`
- Functions are defined in the assistant's `functions` array
- Voice settings are separate from the prompt
- Use `serverUrl` for webhook-based function execution

### Retell AI
- System prompt goes in the agent's prompt field
- Functions are configured as tools
- Voice and LLM are configured separately
- Supports custom LLM endpoints

### ElevenLabs Conversational AI
- System prompt goes in the agent's instructions
- Tools are configured separately
- Knowledge base can supplement the prompt
- Voice is selected from the ElevenLabs library

### Bland AI
- System prompt goes in the agent configuration
- Supports custom tools via API
- Voice selection is part of the agent setup

### Custom Builds (OpenAI Realtime, etc.)
- System prompt is the first message in the conversation
- Function definitions follow the OpenAI function calling spec
- Voice synthesis is handled by your chosen TTS provider

---

## Need Help?

For custom template builds or implementation support:

- GitHub: [TRivers01](https://github.com/TRivers01)
- Website: [strategicdynamicsgroup.com](https://strategicdynamicsgroup.com)
