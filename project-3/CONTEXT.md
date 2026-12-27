# CONTEXT.md — Project 3: KhanaBox Support Ticket Desk

## Goal
Build a single-file rule-based web app (`index.html`) that sorts KhanaBox customer support messages (English & Roman Urdu), puts urgent tickets first, routes Health & Safety and unsure tickets to a separate Human Queue, masks sensitive data, and drafts safe replies.

## Who uses it
KhanaBox customer support agents and managers in Karachi.

## Data files
- `data/tickets.csv`: `ticket, customer, message, refund_asked`

## Rules
1. **Rule clash resolution**: Health and safety tickets are **handled ONLY by a human** (no auto-reply is sent; label is `"Human replies"` and routed immediately to the Human Queue). Safety overrides immediate auto-reply.
2. **Urgency & Types**:
   - `Health and safety` → **High** (illness, vomiting/ulti, allergy/peanuts, foreign object/plastic in food)
   - `Delivery` → **Medium** (late order, lost rider, sarcastic late comments)
   - `Wrong or missing item` → **Medium** (missing raita, short quantity, wrong dish delivered)
   - `Food quality` → **Medium** (cold/thanda food, bad taste)
   - `Payment or refund` → **Medium** (double charge, unreturned refund, wrong delivery fee, cancel order)
   - `Question or thanks` → **Low** (delivery areas, holiday/opening hours, thank you/shukriya)
   - `Needs human` → **Medium** (ambiguous/unclear message — never guess)
3. **Refund routing**:
   - Refunds **above Rs 2,000** go to **Manager**.
   - Refunds **Rs 2,000 or less** go to **Support Agent**.
   - Replies **never** claim a refund is already completed.
4. **Privacy**: Automatically mask OTPs (4–6 digit codes) and card numbers on screen (`[OTP HIDDEN]` / `[CARD HIDDEN]`). Never ask for OTPs or card numbers.
5. **Demo labels**: Every ticket displays reply text, label (`"Auto reply"` or `"Human replies"`), and handler (`Human Queue`, `Manager`, or `Support Agent`).

## Do not
- One file called `index.html`, only HTML, CSS and JavaScript, do not install anything.
- Do not use ticket numbers or customer names in sorting rules — classify strictly from message text and refund amount.

## Done when
- All 4 health tickets are in the Human Queue, High urgency is sorted first, OTPs/card numbers are masked, refunds > Rs 2,000 go to Manager, replies never claim refund is done, and the "Test New Message" box works live.

## Done so far
- Complete rule-based classifier, OTP/card redactor, Human Queue, sorted ticket desk, and live message tester implemented in `index.html`.

## Next
- Test all 20 CSV tickets plus 5 custom Roman Urdu / spelling-mistake edge cases.
