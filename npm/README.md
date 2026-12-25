# QuoteLoupe HVAC Quote Checklist

A small, dependency-free checklist for comparing HVAC quotes in California, USA, by Alex Smith.

- [QuoteLoupe](https://quoteloupe.com/)
- [HVAC Quote Checker](https://quoteloupe.com/hvac-quote-checker/)
- [QuoteLoupe Guides](https://quoteloupe.com/guides/)

## Checklist

- Equipment make, model, capacity, and efficiency rating (SEER2/HSPF2/AFUE)
- Load calculation and ductwork inspection included
- Itemized equipment, labor, permits, disposal, and electrical work
- Warranty terms for parts, compressor, and labor
- Rebates, tax credits, financing, and total out-the-door price
- Installation timeline, licensing, and insurance
- Thermostat, condensate, refrigerant lines, and pad/stand included or excluded

## Usage

    const { checklist, links } = require('quoteloupe');
    console.log(checklist);
    console.log(links.checker);

For a guided review, use the [HVAC Quote Checker](https://quoteloupe.com/hvac-quote-checker/), browse the [guides](https://quoteloupe.com/guides/), or start at [QuoteLoupe](https://quoteloupe.com/).

MIT - Alex Smith, California, USA
