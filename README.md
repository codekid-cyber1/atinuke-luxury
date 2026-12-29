# Atinuke Luxury

An online store and lookbook for Atinuke Luxury, a womenswear brand in Ilorin, Nigeria. It sells two-piece sets, embroidered boubous and fabrics, with orders sent on WhatsApp.

**Live site:** https://atinuke-luxury.vercel.app

## Features

- A lookbook with filters for sets, boubous and fabrics
- Outfit sizes, plus fabric priced by the yard (2, 5 or 10 yards)
- An order bag that stays saved after a refresh
- Delivery choices: same-day in Ilorin, worldwide shipping or pickup
- WhatsApp buttons for a quick order, the full bag or a bespoke fitting
- A layout that works on phones and computers

## How ordering works

The site adds up the bag, writes a WhatsApp message with the items, sizes, delivery choice and total, then opens the chat. There is no online payment, and orders are not stored in a database.

## Built with

Next.js, React, TypeScript, Tailwind CSS and Motion. The project was started from a Google AI Studio template.

## Run it on your computer

You need Node.js 22 or newer. No API keys are needed.

```bash
git clone https://github.com/codekid-cyber1/atinuke-luxury.git
cd atinuke-luxury
npm install
npm run dev
```

Open http://localhost:3000.

To test the bag, yard prices and WhatsApp messages:

```bash
npx tsx --test lib/bag.test.ts
```

## Change things

| File | What you can change |
|---|---|
| `lib/catalog.ts` | Products, prices, sizes and photos |
| `lib/bag.ts` | WhatsApp number, delivery choices and bag calculations |
| `components/HeroSection.tsx` | The top of the page |
| `components/LookbookSection.tsx` | The product grid |
| `components/OrderBagDrawer.tsx` | The order bag |

## Author

Built by [Abdulmujeeb Awodi](https://codekid-dev.vercel.app).
