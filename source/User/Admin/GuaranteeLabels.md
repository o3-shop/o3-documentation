# EU guarantee labels

EU law (Directive (EU) 2024/825 and Regulation (EU) 2025/1960) asks for two harmonised labels in online shops. O3-Shop shows them from the core, since 1.7.0. This page tells you what to switch on and what to enter.

:::{attention}
This page describes the function. It is not legal advice. Ask your lawyer whether and how the rules apply to your shop. The rules apply from 27 September 2026.
:::

## The two labels

| Label | What it is | Who needs it |
|---|---|---|
| Legal guarantee notice | A fixed EU image that reminds the consumer of the statutory guarantee. One per shop, in the footer. German and English images ship with the shop. | Every shop that sells to consumers. Pure B2B shops are not affected. |
| Guarantee label | A fixed EU image with three entries: years, guarantor, model. Shown for a product, on the product page, in the checkout and in the order confirmation email. | Only a product with a free durability guarantee of the **producer** (not of you) for the whole product for **more than 2 years**, when you know the details. |

You are not obliged to research whether a producer gives a guarantee. Enter it only when the information is available to you (data sheet, packaging, B2B catalogue). If you show the label, you also advertise the guarantee, and you must provide its conditions (§479 BGB).

## Switch the labels on

Open *Customer Info*, *EU Guarantee Labels*.

| Setting | Meaning |
|---|---|
| Show legal-guarantee notice (EU-harmonised) in the shop | The notice in the footer. |
| Show guarantee label (EU-harmonised) on products | The product labels. |

A new shop starts with both on. In a shop that you updated, both are off until you switch them on. Save.

## Enter the guarantee for a product

Open *Administer Products*, *Products*, choose the product, tab *Extended*. In the group *Producer guarantee (EU guarantee label)*:

| Field | Meaning |
|---|---|
| Guarantee duration | Whole years. The label is shown only above 2. Months cannot be shown on the label, so a guarantee of 30 months does not qualify. |
| Guarantor (producer/brand) | The name on the label. If empty, the title of the manufacturer assigned to the product is used. |
| Model designation | The model on the label. If empty, the article number is used, and if that is empty too, the product title. |
| Guarantee conditions (§479 BGB) | The conditions text. It shows below the label as an expandable section. |

A variant with empty fields uses the values of its parent product.

Saving is never blocked. You get a hint instead:

- With 1 or 2 years: the label is only shown above 2 years.
- With more than 2 years but no guarantor and no manufacturer: the label cannot be shown without a guarantor.

If the label cannot be made although the product qualifies, the storefront shows a text with the guarantee facts, not an empty space.

## Texts you can edit

The CMS page `o3_guarantee_notice_info` (*Customer Info*, *CMS Pages*) adds your own text below the notice in the footer. It is inactive and empty at first. The images themselves cannot be edited.

## Requirements

- The PHP extension GD with FreeType support (`imagettftext`). The shop draws the label image from the three entries. See *Service*, *System health*. Without it, the storefront shows the text instead of the image.
- Generated images are stored in `out/pictures/generated/guarantee/` and made again when an entry changes. The directory must be writable (see [`shop:doctor`](../Operation/Doctor.md)).
- A theme that shows the labels. A custom theme must include them.
