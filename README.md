<p align="center">
  <img src="https://img.shields.io/badge/Templates-6%20Industries-10B981?style=for-the-badge" alt="6 Industries" />
  <img src="https://img.shields.io/badge/Platform-Vapi%20%7C%20Retell%20%7C%20ElevenLabs-6C63FF?style=for-the-badge" alt="Multi-Platform" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge" alt="Production Ready" />
</p>

# AI Receptionist Templates

> Battle-tested system prompt templates for building AI voice receptionists across six industries. Drop them into Vapi, Retell AI, or ElevenLabs Conversational AI and start booking appointments in minutes.

These templates are the result of building AI receptionists for real businesses. Each one handles the nuances of its industry: dental offices need insurance verification, law firms need urgency detection, HVAC companies need emergency dispatch, salons need stylist matching, real estate offices need buyer qualification, and gyms need class scheduling. Every template includes complete conversation phases, intake logic, edge case handling, and post-call automation triggers.

---

## Supported Industries

| Industry | Template | Key Capabilities |
|---|---|---|
| **Dental** | [`templates/dental.md`](templates/dental.md) | Insurance verification, emergency triage, new patient onboarding, hygiene scheduling |
| **Legal** | [`templates/legal.md`](templates/legal.md) | Practice area routing, urgency flagging, conflict check intake, consultation booking |
| **HVAC** | [`templates/hvac.md`](templates/hvac.md) | Emergency dispatch, technician scheduling, service estimates, maintenance plans |
| **Salon & Spa** | [`templates/salon.md`](templates/salon.md) | Stylist matching, service menu navigation, waitlist management, product recommendations |
| **Real Estate** | [`templates/real-estate.md`](templates/real-estate.md) | Property inquiries, showing scheduling, buyer/seller qualification, agent matching |
| **Gym & Fitness** | [`templates/gym.md`](templates/gym.md) | Class booking, membership inquiries, tour scheduling, trainer matching |

---

## What's Inside Each Template

Every template follows a consistent structure:

```
1. Agent Identity & Personality
2. Core Responsibilities
3. Conversation Phases
   - Greeting
   - Caller Identification
   - Needs Assessment
   - Industry-Specific Intake
   - Appointment/Service Booking
   - Edge Cases & Escalation
   - Closing
4. Rules & Guardrails
5. Data Collection Schema
6. Post-Call Automation Triggers
```

---

## How to Use

### Option 1: Vapi

1. Copy the template content
2. Paste into the **System Prompt** field of your Vapi assistant
3. Replace all `{{placeholder}}` values with your business details
4. Add your function definitions for `checkAvailability` and `bookAppointment`
5. Connect your Twilio number and test

### Option 2: Retell AI

1. Create a new agent in Retell
2. Paste the template into the system prompt
3. Replace placeholders
4. Configure your LLM provider and voice
5. Test with the built-in phone simulator

### Option 3: ElevenLabs Conversational AI

1. Create a new Conversational AI agent
2. Paste the template into the agent instructions
3. Replace placeholders
4. Add your knowledge base and tools
5. Deploy and test

### Option 4: Any LLM-Based System

These templates work with any system that accepts a system prompt:
- OpenAI Realtime API
- Bland AI
- Synthflow
- Custom builds with GPT-4 / Claude

---

## Placeholder Reference

Every template uses `{{double_brace}}` placeholders. Here's the full list:

| Placeholder | Description | Example |
|---|---|---|
| `{{business_name}}` | Your business name | "Bright Smile Dental" |
| `{{business_type}}` | Industry category | "dental" |
| `{{business_hours}}` | Operating hours | "Mon-Fri 8AM-5PM" |
| `{{business_address}}` | Physical location | "123 Main St, City, ST 12345" |
| `{{business_phone}}` | Main phone number | "(555) 123-4567" |
| `{{agent_name}}` | AI receptionist name | "Zoey" |
| `{{booking_link}}` | Online booking URL | "https://cal.com/yourbiz" |
| `{{after_hours_message}}` | Custom after-hours note | "We open at 8 AM tomorrow" |

---

## Architecture Overview

```
  +--------------------+
  |   Inbound Call     |
  |   (Twilio/SIP)     |
  +--------------------+
           |
           v
  +--------------------+
  |  Voice AI Platform |
  |  (Vapi / Retell /  |
  |   ElevenLabs)      |
  |                    |
  |  System Prompt:    |
  |  [THIS TEMPLATE]   |
  +--------------------+
       |          |
       v          v
  +--------+  +--------+
  | Check  |  | Book   |
  | Avail. |  | Appt.  |
  +--------+  +--------+
       |          |
       v          v
  +--------------------+
  | n8n / Make / Zapier|
  | (Automation Layer) |
  +--------------------+
       |          |
       v          v
  +--------+  +--------+
  | Cal.com|  | CRM    |
  | (Sched)|  | (GHL)  |
  +--------+  +--------+
```

---

## Customization

See the [CUSTOMIZATION.md](CUSTOMIZATION.md) guide for:

- Adapting templates for unlisted industries
- Adding multilingual support
- Integrating custom knowledge bases
- Fine-tuning personality and tone
- Building industry-specific function calls

---

## Project Structure

```
ai-receptionist-templates/
  templates/
    dental.md          # Dental office receptionist
    legal.md           # Law firm receptionist
    hvac.md            # HVAC company receptionist
    salon.md           # Salon & spa receptionist
    real-estate.md     # Real estate office receptionist
    gym.md             # Gym & fitness receptionist
  CUSTOMIZATION.md     # How to adapt templates
  README.md            # This file
```

---

## FAQ

**Q: Do I need a specific voice AI platform?**
A: No. These are system prompts that work with any platform that supports them. Vapi, Retell, ElevenLabs, Bland, Synthflow, or a custom build.

**Q: Can I use these for outbound calls?**
A: These are optimized for inbound reception, but you can adapt them for outbound appointment confirmations and follow-ups.

**Q: How do I add a new industry?**
A: See [CUSTOMIZATION.md](CUSTOMIZATION.md). The template structure is consistent, so you can duplicate any existing template and modify the industry-specific sections.

**Q: Do these include the backend automation?**
A: The templates include triggers and data schemas for post-call automation. The actual n8n/Make workflows are in the companion repo: [ai-voice-receptionist-n8n](https://github.com/TRivers01/ai-voice-receptionist-n8n).

---

## Related Repos

| Repo | Description |
|---|---|
| [ai-voice-receptionist-n8n](https://github.com/TRivers01/ai-voice-receptionist-n8n) | n8n automation workflows for AI receptionists |
| [vapi-appointment-booker](https://github.com/TRivers01/vapi-appointment-booker) | Complete Vapi agent with Cal.com appointment booking |

---

## License

MIT

---

<p align="center">
  Built by <a href="https://github.com/TRivers01">Tracie Rivers</a> | <a href="https://strategicdynamicsgroup.com">Strategic Dynamics Group</a>
</p>
