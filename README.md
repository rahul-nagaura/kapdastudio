# KapdaStudio
**Product photos for your shop, made easy.**

KapdaStudio helps Indian clothing sellers turn a simple garment photo into a
professional, ready-to-post marketing image: no photographer, no designer,
no editing skills needed.

🔗 **Live app:** [your-netlify-link]

![KapdaStudio screenshot](screenshot.png)

---

## The Problem

Small clothing shops in India sell heavily through Instagram and WhatsApp.
To sell online, they need professional-looking product photos. But:

- **Model photoshoots are expensive.** Hiring models, photographers and
  studios isn't practical for a shop adding new stock every week.
- **Flat or hanger photos don't sell.** Customers want to see how a saree
  drapes or how a kurti fits.
- **AI image tools are powerful but hard to use.** Getting a good result
  from ChatGPT or Gemini needs a detailed, well-written prompt, which most
  shop owners don't know how to write.
- **Branding is manual.** Adding a logo, phone number and address to every
  post takes time in separate editing apps.

## How It Started: Our Pilot Client

We built KapdaStudio for **Vishal Fashion**, a family clothing store in
Udhna, Surat. Their goal was simple: post new products regularly, with
professional photos, without the cost and time of photoshoots.

Before KapdaStudio, creating one post took [ ] and cost [ ].
Vishal Fashion has used KapdaStudio as a **paying client for 3 months**.

### Results with Vishal Fashion
| Metric | Before | After |
|---|---|---|
| Time to create one post | [ ] | [ ] |
| Posts per week | [ ] | [ ] |
| Cost per product photo | [ ] | [ ] |
| [Instagram reach / enquiries] | [ ] | [ ] |

> "[Short quote from the Vishal Fashion owner]"
> — [Name], Vishal Fashion

## The Solution

KapdaStudio has two tools:

### 1. Create Prompt
A step-by-step guide that builds an expert-level AI prompt in under a minute.
- Choose the garment: Saree, Kurti, Lehenga, Salwar Suit, Kurta, Sherwani and more
- Choose a model, style and format (Instagram Post, Story, Square or website photo)
- Copy the prompt, or tap **Open App** to go straight to ChatGPT or Gemini
- Upload the garment photo, paste, and get a model photo

### 2. Add My Branding
- Upload the photo and add your logo, WhatsApp number and shop address
- Details are saved, so you enter them only once
- Download a branded image, ready to post

## Key Product Decisions

| Decision | Why |
|---|---|
| **Use ChatGPT/Gemini instead of building our own AI image generator** | Shop owners already have free access. This kept our costs at zero per image and let us focus on the real problem: writing good prompts. |
| **Garment-specific instructions** (e.g. saree draping style) | Early results got Indian garments wrong. Telling the AI exactly how to show each garment fixed this. |
| **Garment accuracy as the #1 rule** | A product photo that changes the garment's color or design is useless for selling. |
| **Mismatch warnings and smart model filtering** | Users sometimes picked a model that didn't suit the garment, producing poor images. The app now shows matching models first. |
| **Mobile-first, step-by-step design** | Our users are busy shop owners on phones, not designers on laptops. |
| **Everything runs on the user's device** | Photos and logos are never uploaded to our servers: better privacy, no hosting costs, and it scales to any number of users. |
| **Presets for common needs** | Most users want "Saree for Instagram," not 9 settings. One tap does it. |

## What We Learned from the Pilot
- [Learning 1, e.g. "The owner found copying and switching apps confusing → we added Open App"]
- [Learning 2]
- [Learning 3]

## From One Client to Every Seller

After 3 months of proven use with Vishal Fashion, we're opening KapdaStudio
to all Indian clothing sellers. We removed client-specific details, added
saved shop profiles, and rebuilt the interface for mobile.

## Roadmap
- [ ] Hindi and Gujarati language options
- [ ] More garment types and regional styles
- [ ] Batch branding for multiple photos at once
- [ ] Usage analytics to guide improvements
- [ ] Built-in image generation (paid plan, future)

## Tech
- Single self-contained HTML file (HTML, CSS, JavaScript): no frameworks, no backend
- Hosted on Netlify
- Shop details saved locally in the browser (localStorage)
- Light and dark mode

## Privacy
Your photos and logo stay on your device and are never uploaded to our servers.

---
Built by [Your Name] · [LinkedIn link]
