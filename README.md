# MiniBroker AI

A voice note goes in, a client card comes out. MiniBroker AI is my own product for property brokers in Egypt and the Gulf, and it works inside WhatsApp and Telegram. There is a short demo of the idea on [my site](https://kareemamgad.com/work/minibroker-ai).

## The problem

A broker finishes a call, starts the next one, and by evening has forgotten which client refused the ground floor. Most of them will not open an app to write it down. They do send voice notes all day, though. So that is the only thing MiniBroker asks for.

## An example

The broker says, in Egyptian Arabic:

> قابلت أستاذ سامح، عايز شقة 3 غرف في التجمع، معاه 6 مليون كاش، ومش عايز أرضي، وهكلمه الخميس

and gets back:

| | |
|---|---|
| Client | Sameh |
| Wants | Apartment, 3 bedrooms, New Cairo |
| Budget | 6,000,000 EGP, cash |
| Limits | No ground floor |
| Next step | Call on Thursday, saved as a real date |

The name and the numbers are invented for this page.

At nine the next morning, the broker gets one message with the follow-ups of the day. Each has a WhatsApp text ready to edit and send. The broker sends it, not the machine.

## Who it helps

Independent brokers and small offices, the people who keep clients in their head and in chat threads. It understands Egyptian and Gulf Arabic, Arabic typed in Latin letters, and English.

## What I used, and why

**Python and FastAPI.** WhatsApp sends each message to an address and expects a fast reply. FastAPI takes the message, answers at once, and does the slow work after.

**Speech to text, chosen by testing.** I tried three setups on real Arabic phrases and kept the one that understood them. Names of areas and compounds were the hard part.

**Two AI providers.** If the first one fails, the request moves to the second. If both are down, plain rules read the text, and the broker still gets a card.

**A fixed form for every answer.** The model's reply is checked before anything is saved: is this a real currency, is that a person's name or a place? A model can be wrong with full confidence, so it does not write to the database by itself.

## What is not here

The code, the prompts and the detailed design are private, because the product is still new. [`structure/voice-note-steps.md`](structure/voice-note-steps.md) shows the road a voice note takes, without the details. If you want to talk about how it works, or see it running, write to me.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
