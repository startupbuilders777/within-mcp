# The tools, in full

Read from `https://shopwithin.co/mcp` on 2026-12-23: within · luxury boutiques 0.3.1, 35 tools and 6 starter prompts. Every tool only reads. This page is written by `npm run tools-doc`, so it says what the server says.

## Contents

- [`search_pieces`](#search_pieces): Search clothes, shoes and bags in stock
- [`get_piece`](#get_piece): One item in full
- [`piece_fit`](#piece_fit): How an item fits
- [`find_notes`](#find_notes): Guides and answers from within
- [`trending_now`](#trending_now): What is trending this week
- [`similar_pieces`](#similar_pieces): Find similar items
- [`list_boutiques`](#list_boutiques): Boutiques that sell on within
- [`boutique_shelf`](#boutique_shelf): What one boutique has in stock
- [`visual_search`](#visual_search): Find it from a photo
- [`convert_size`](#convert_size): Convert a size
- [`estimate_duty`](#estimate_duty): Estimate import duty and tax
- [`new_arrivals`](#new_arrivals): Just in: new arrivals
- [`on_sale`](#on_sale): On sale now
- [`gift_ideas`](#gift_ideas): Gift ideas
- [`outfit_ideas`](#outfit_ideas): Outfit ideas
- [`wear_with`](#wear_with): What to wear with it
- [`boutique_directory`](#boutique_directory): Find boutiques in a city
- [`boutique_details`](#boutique_details): One boutique: address, hours, designers
- [`delivery_and_returns`](#delivery_and_returns): Delivery, pickup and returns at a boutique
- [`delivered_price`](#delivered_price): What an item costs delivered
- [`pickup_today`](#pickup_today): Pick up in a shop
- [`designer_guide`](#designer_guide): Designer guide: facts, stock and stockists
- [`where_to_buy`](#where_to_buy): Where to buy it
- [`price_check`](#price_check): Price check: what it costs right now
- [`brands_like`](#brands_like): Similar brands: designers like this one
- [`compare_pieces`](#compare_pieces): Compare items side by side
- [`price_history`](#price_history): Price history: one item
- [`designer_sales`](#designer_sales): When a designer is marked down
- [`discount_check`](#discount_check): Is this discount real
- [`wait_or_buy`](#wait_or_buy): Wait for a sale or buy now
- [`deals_finder`](#deals_finder): Deals by budget, size and cut
- [`preowned_vs_new`](#preowned_vs_new): Pre-owned against new
- [`money_rate`](#money_rate): Canadian dollars in your money today
- [`designers_in_size`](#designers_in_size): Designers in your size
- [`designer_in_size`](#designer_in_size): A designer in your size

## search_pieces

**Search clothes, shoes and bags in stock**

Use this when someone wants to find or buy something to wear: an item, a designer, a size, a price limit or a city ('Jordan 4 in a US 10 under $500'). It gives items in stock now at independent boutiques, with the price, the sizes left, the shop and the page to buy. For sale prices use on_sale, for outfits use outfit_ideas. Not for mass market stores.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `query` | string | no | What the shopper wants, in plain words: 'black leather loafers', 'Lemaire', 'a birthday gift for my dad under $300'. |
| `brands` | list of string | no | Designer or house names to restrict to, exactly as they appear in results. |
| `categories` | list of string | no | Product types to restrict to, e.g. 'Sneakers', 'Bags'; take values from a previous result's facets. |
| `sizes` | list of string | no | Sizes that must be in stock, as labelled on the shelf: 'M', '42', 'US 9', 'IT 38'. |
| `boutiques` | list of string | no | Boutiques to restrict to, by the name shown on boutiques and pieces (e.g. 'wdlt117'). |
| `city` | string | no | The city the boutiques are in, e.g. 'Toronto': a place to shop, not the shopper's own location. If within has no boutiques there yet, the answer says so and names the cities that have them. |
| `department` | `women`, `men` | no | Only women's or only men's. |
| `price_min` | number | no | Lowest price to include, in the boutique's currency. |
| `price_max` | number | no | Highest price to include, in the boutique's currency. |
| `sort` | `relevance`, `newest`, `price_low_to_high`, `price_high_to_low` | no |  |
| `lens` | `new`, `trending`, `sale` | no | Browse a shelf instead of searching: 'new' = just arrived, 'trending' = what people are saving, 'sale' = marked down. Ignored when a query or filters are given. |
| `limit` | integer | no | Pieces per page, default 12. |
| `offset` | integer | no | Pieces to skip; use next_offset from the previous page. |

## get_piece

**One item in full**

Use this when someone asks about one item already found, pastes a shopwithin.co link, or asks if their size is left. It gives the full description, every size in stock, photos, the price and any old price, pickup or delivery, and the page to buy. It can also give the price of the same item at other shops; 'about' marks a price turned into another currency. To find items, use search_pieces.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | A shopwithin.co piece link, e.g. https://shopwithin.co/product/<boutique>/<id>. |
| `boutique_domain` | string | no | The piece's boutique_domain from a previous result. |
| `id` | string | no | The piece's id from a previous result. |

## piece_fit

**How an item fits**

Use this when someone asks how one item fits, which size to take, what it is made of or how warm it is. It gives the item's measurements, the designer's size chart, notes on running small or large, the model's size, and the fabric where the shop gives it. Add the size they usually wear. For sizes from one country to another, use convert_size.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | A shopwithin.co piece link, e.g. https://shopwithin.co/product/<boutique>/<id>. |
| `boutique_domain` | string | no | The piece's boutique_domain from a previous result. |
| `id` | string | no | The piece's id from a previous result. |
| `usual_size` | string | no | The size the person usually wears, as they say it: 'M', 'IT 48', 'US 9', '32 waist'. |

## find_notes

**Guides and answers from within**

Use this when someone asks a how, which or 'is it worth it' question about designer fashion: how a brand's sizes run, where to shop in a city, how to tell real from fake. It gives up to five guides, each with one line and a link. To find items to buy, use search_pieces.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `query` | string | yes | The question in plain words: 'how do Margiela tabis run', 'Ossington shops', 'winter wedding coat'. |
| `limit` | integer | no |  |

## trending_now

**What is trending this week**

Use this when someone asks what is trending or popular in designer fashion this week, in all or in one kind such as sneakers, bags, jackets, boots or jewelry. It gives up to ten items in order, why each is there, its place last week and the page to buy. It covers this week only. For what just came in, use new_arrivals.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `dept` | `women`, `men` | no | The women's or the men's chart; leave out for everyone's. |
| `kind` | `sneakers`, `boots`, `loafers`, `sandals`, `heels`, `jackets`, `hoodies`, `knitwear`, `t-shirts`, `shirts`, `pants`, `jeans`, `shorts`, `dresses`, `skirts`, `suits`, `activewear`, `bags`, `jewelry`, `watches`, `eyewear`, `hats`, `scarves`, `wallets`, `belts` | no | One kind of piece, e.g. 'sneakers', 'bags', 'jackets', 'boots', 'jewelry', 'dresses'. |
| `limit` | integer | no | How many places to return, up to ten, default 10. |

## similar_pieces

**Find similar items**

Use this when someone likes one item but wants others like it: a lower price, another size or another shop. It gives items in stock with the same look. It needs the item's shopwithin.co link. If they have a photo and no link, use visual_search.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | A shopwithin.co piece link. |
| `boutique_domain` | string | no |  |
| `id` | string | no |  |
| `limit` | integer | no | Default 8. |

## list_boutiques

**Boutiques that sell on within**

Use this when someone asks which boutiques sell on within, in all or in one city. It gives each shop's area, opening hours, how many items it has, and pickup or delivery. For any other shop in a city, use boutique_directory.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `city` | string | no | The city the boutiques are in, e.g. 'Toronto': a place to shop, not the shopper's own location. |

## boutique_shelf

**What one boutique has in stock**

Use this when someone names one boutique that sells on within and wants to see what it has ('what sneakers does Utopia have'). It gives that shop's items, newest first, with sizes and prices. To search every shop at once, use search_pieces.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `boutique_domain` | string | yes | The boutique, by the name shown on boutiques and pieces (e.g. 'utopia'). |
| `query` | string | no | Search inside this boutique only. |
| `limit` | integer | no | Default 12. |
| `offset` | integer | no |  |

## visual_search

**Find it from a photo**

Use this when someone shares a photo, a screenshot, or a TikTok or Pinterest link and wants to find that item or something like it. It gives close matches first, then items with a similar look, all in stock. Instagram links can not be read; ask for a screenshot. Photos are not kept.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `image_url` | string | no | A direct, publicly reachable JPEG, PNG or WebP URL (under 1.5 MB). |
| `image_base64` | string | no | The image bytes, base64 encoded (under 1.5 MB decoded). |
| `media_type` | `image/jpeg`, `image/png`, `image/webp` | no | Required with image_base64. |
| `post_url` | string | no | A TikTok or Pinterest post link; the photograph is read from the post. |
| `image_file` | object | no | A photograph the shopper uploaded in the chat; the host passes the file here. |

## convert_size

**Convert a size**

Use this when someone asks what their size is in another country (EU 42 in US shoes, a UK N ring) or in one designer's own chart. It gives the size in every system, with the source and the day it was read. A number with no country can be two sizes in one brand; then it gives both. For how one item fits, use piece_fit.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `kind` | `rings`, `shoes`, `clothing`, `suits`, `belts`, `hats` | no | What is being sized: rings, shoes, clothing, suits, belts or hats. |
| `designer` | string | no | A designer's name, e.g. 'Canada Goose', to read that designer's own charts instead of a kind. |
| `from` | string | no | The system the size is written in, as a key this tool lists, e.g. 'us', 'uk', 'eu'. |
| `size` | string | no | The size as printed, e.g. '7', 'N 1/2', '42', 'M'. |
| `to` | string | no | Optional: one system key to lead the answer with. |
| `department` | `women`, `men` | no | Optional: only women's or men's tables. |
| `table` | string | no | Optional: one table or chart id this tool lists. |

## estimate_duty

**Estimate import duty and tax**

Use this when someone asks about customs, duty, tariffs or import tax on clothes, shoes, bags, jewellery or a watch from any shop, sent to the US, Canada, the UK or Australia. It gives each charge with its official source, and a total. It is an estimate; the carrier's bill is the final word. For an item on within, use delivered_price.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `to` | `us`, `canada`, `uk`, `australia` | yes | Where the piece is shipped to. |
| `price` | number | yes | The price, without shipping. |
| `currency` | `CAD`, `USD`, `GBP`, `EUR`, `AUD` | yes | The currency of the price. |
| `kind` | string | yes | What the piece is, one of: coat-wool, coat-cotton, coat-polyester, puffer-down, jacket-wool, jacket-cotton, jacket-polyester, jacket-leather, blazer-wool, blazer-cotton, blazer-polyester, trousers-wool, trousers-cotton, trousers-polyester, dress-wool, dress-cotton, dress-silk, dress-polyester, skirt-wool, skirt-cotton, skirt-polyester, shirt-cotton, shirt-silk, shirt-polyester, tshirt-cotton, tshirt-polyester, sweater-cashmere, sweater-wool, sweater-cotton, sweater-polyester, shoes-leather, sneakers-leather, boots-leather, sneakers-textile, bag-leather, bag-textile, wallet-leather, jewellery-gold, jewellery-silver, jewellery-costume, watch-automatic, watch-gold, belt-leather, scarf-silk, scarf-wool, tie-silk, sunglasses. |
| `department` | `women`, `men` | no | Women's or men's; some duty rates differ. |
| `made_in` | string | yes | Two letter country code of where it was made, e.g. IT, FR, CA, US, JP. |
| `ships_from` | string | yes | Two letter country code of where it ships from. |
| `ship_by` | string | no | us: fedex, courier or post. canada: fedex, courier or post. uk: royalmail, parcelforce or courier. australia: courier or post. |
| `region` | string | no | Canada only: the province code, e.g. ON, QC, BC. |
| `shipping` | number | no | Optional shipping cost, in the price's currency. |
| `weight_kg` | number | no | Optional weight; a few US lines add a charge per kilogram. |
| `usmca` | boolean | no | US only: true if a piece made in Canada or Mexico qualifies under USMCA. |

## new_arrivals

**Just in: new arrivals**

Use this when someone asks what is new or just came in, in all or from one designer, kind, boutique or city. It gives the newest items in stock first, with the price, the sizes left and the page to buy. For what is popular, use trending_now.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designers` | list of string | no | Designer or brand names, as they appear in results: 'Rick Owens', 'Chrome Hearts'. |
| `categories` | list of string | no | Kinds of item, e.g. 'Sneakers', 'Jackets', 'Bags'; take values from a search result's facets. |
| `department` | `women`, `men` | no | Only women's or only men's. |
| `boutiques` | list of string | no | Boutiques to read, by the name shown on boutiques and items (e.g. 'wdlt117'). |
| `city` | string | no | The city the boutiques are in, e.g. 'Toronto': a place to shop, not the shopper's own location. |
| `price_max` | number | no | Highest price to include, in the boutique's currency. |
| `limit` | integer | no | Items per page, default 12. |
| `offset` | integer | no | Items to skip; use next_offset from the page before. |

## on_sale

**On sale now**

Use this when someone asks for a sale, a deal, an outlet or a price drop on designer clothes, shoes or bags ('Canada Goose sale'). It gives items marked down today with the old price, the price now, how much is off, the sizes left and the page to buy. For a budget and a smallest discount, use deals_finder.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designers` | list of string | no | Designer or brand names: 'Canada Goose', 'Stussy', 'Rick Owens'. |
| `categories` | list of string | no | Kinds of item in plain words: 'jackets', 'hats', 'shorts', 'sneakers', 'bags', 'shoes'. |
| `department` | `women`, `men` | no | Women's or men's. Items made for anyone stay in. |
| `sizes` | list of string | no | Sizes that must be in stock, as the shops label them: 'M', '42', 'US 9', 'IT 38'. |
| `boutiques` | list of string | no | Boutiques to read, by the name shown on boutiques and items (e.g. 'wdlt117'). |
| `city` | string | no | The city the boutiques are in, e.g. 'Toronto': a place to shop, not the shopper's own location. |
| `price_max` | number | no | Highest price now, in the boutique's currency. |
| `order` | `biggest_drop`, `lowest_price`, `newest` | no | biggest_drop (the default): the biggest markdown first. lowest_price: the cheapest first. newest: among the marked-down items, the ones that arrived at the boutiques last come first. |
| `limit` | integer | no | Items per page, default 12. |
| `offset` | integer | no | Items to skip; use next_offset from the page before. |

## gift_ideas

**Gift ideas**

Use this when someone asks for a gift: for her, for him, for anyone, or under a budget. It gives gifts in stock that come in one size, such as jewelry, wallets, hats, scarves and candles, with the price, the shop and the page to buy. To look for one exact item, use search_pieces.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `recipient` | string | no | Who the gift is for, in plain words: 'her', 'him', 'my dad', 'girlfriend', 'mom', 'anyone'. Left out: gifts for anyone. |
| `budget` | number | no | The most to spend. Read in Canadian dollars, the boutiques' own prices. |
| `kind` | string | no | A kind of gift or a word to look for: 'jewelry', 'wallet', 'candle', 'sunglasses', 'made in Canada', 'sneakers'. |
| `limit` | integer | no | Most gifts to return, default 12. |

## outfit_ideas

**Outfit ideas**

Use this when someone asks what to wear to an event, in a season or in a style ('winter wedding guest', 'streetwear'). It gives up to five outfits within has put together, with the items in stock and their links. To build an outfit around one item they have found, use wear_with.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `query` | string | yes | The question or the occasion in plain words: 'christmas outfits', 'what to wear to the ballet', 'gym outfit men', 'guidi boots outfit'. |
| `department` | `women`, `men` | no | Only outfits for women or only for men. Outfits made for anyone stay in. |

## wear_with

**What to wear with it**

Use this when someone has found one item and asks what goes with it or how to style it. It gives the coat, jeans, shoes or bag that within puts with it, each in stock with the price, the sizes and the page to buy. It needs the item's shopwithin.co link. For an event or a season, use outfit_ideas.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | The item's shopwithin.co product page link, e.g. https://shopwithin.co/product/<boutique>/<words>/<id>. |
| `boutique_domain` | string | no | The item's boutique_domain from another result. |
| `id` | string | no | The item's id from another result. |
| `department` | `women`, `men` | no | For an item made for anyone: keep the row to women's or to men's. An item made for women or for men keeps its own. |
| `limit` | integer | no | Most items to return, default 8. |

## boutique_directory

**Find boutiques in a city**

Use this when someone asks for clothing stores or boutiques in a city or area: luxury, vintage, consignment or sneaker shops, or shops that carry a designer. It gives each shop's kind, street, some of its designers and a link. The list is A to Z, with no ratings, and most of these shops do not sell on within. For one shop by name, use boutique_details.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `city` | string | no | The city the shops are in, e.g. 'Toronto', 'New York', 'Melbourne': a place to shop, not the shopper's own location. A part of a city works too: 'Brooklyn'. |
| `country` | string | no | A country name or two letter code, e.g. 'Australia', to search every city in it or to list its cities. |
| `neighbourhood` | string | no | A neighbourhood in the city, e.g. 'Yorkville', 'SoHo', 'Le Marais'. |
| `kind` | string | no | The kind of shop, one of: vintage, consignment, archive, sneakers, streetwear, jewellery, watches, menswear, womenswear, concept. |
| `designer` | string | no | A designer or brand the shop stocks, e.g. 'Diesel', 'Goyard', 'Zoe Kratzmann'. |
| `name` | string | no | A word in the shop's name, e.g. 'archive', 'kith'. |
| `limit` | integer | no | Shops per page, default 12. |
| `offset` | integer | no | Shops to skip; use next_offset from the page before. |

## boutique_details

**One boutique: address, hours, designers**

Use this when someone asks about one shop by name: where it is, when it is open, or which brands it carries. It gives the address, the hours with the day they were read, the designers and its page on shopwithin.co. Some shops have no hours here, and there are no phone numbers or reviews. For what a shop has in stock, use boutique_shelf.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `name` | string | no | The shop's name, e.g. 'Miami Twice', 'SW3 Boutique', 'Mohawk General Store'. |
| `city` | string | no | The city the shop is in, when the name is not unique, e.g. 'Paris'. |
| `url` | string | no | The shop's directory page on shopwithin.co, in place of the name, e.g. 'https://shopwithin.co/directory/miami/boutiques/miami-twice'. |

## delivery_and_returns

**Delivery, pickup and returns at a boutique**

Use this when someone asks if a boutique on within ships to their country, what delivery costs, how long it takes, if they can pick up in the shop, or what the return rules are. The answers come from each boutique's own pages. Prices are before duty and tax. For one item's full cost at the door, use delivered_price.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `boutique` | string | no | The boutique, by its name on within, e.g. 'utopia' or 'Due West'. Leave out for every boutique. |
| `country` | string | no | Where it is delivered: a country name or two letter code, e.g. 'Canada', 'US', 'Sweden'. Leave out for Canada and the United States. |

## delivered_price

**What an item costs delivered**

Use this when someone asks what one item on within will cost in all, sent to their country: the price, delivery, duty, tax and fees. When it gives a low and a high figure, say both, never one number between them. When it says duty is missing, say so. It is an estimate; the carrier's bill is the final word. It needs the item's shopwithin.co link. For an item from another shop, use estimate_duty.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | The item's shopwithin.co link, e.g. https://shopwithin.co/product/<boutique>/<words>/<id>. |
| `boutique_domain` | string | no | The item's boutique_domain from a result, with id. |
| `id` | string | no | The item's id from a result, with boutique_domain. |
| `address_type` | `street`, `po_box` | no | For Utopia, give the address type to check delivery. Ontario street delivery also depends on the order value. |
| `variant_id` | string | no | The exact option ID from variant_choices or the item link’s variant parameter. |
| `country` | string | yes | Where it is delivered: a country name or two letter code, e.g. 'US', 'Canada', 'United Kingdom'. |
| `region` | string | no | The province or state: a Canadian province by name or code ('ON', 'Quebec'), a US state by its two letter code ('NY'). Canada needs it for sales tax; some delivery prices differ by province or state. For the UK, give England, Scotland, Wales or Northern Ireland when known. |
| `made_in` | string | no | Where the item was made, as a country name or two letter code (e.g. 'IT'), when the answer says it is missing. It is on the item's label or in its description. |
| `kind` | string | no | What the item is, for the duty rate, when the answer says it is missing. One of: coat-wool, coat-cotton, coat-polyester, puffer-down, jacket-wool, jacket-cotton, jacket-polyester, jacket-leather, blazer-wool, blazer-cotton, blazer-polyester, trousers-wool, trousers-cotton, trousers-polyester, dress-wool, dress-cotton, dress-silk, dress-polyester, skirt-wool, skirt-cotton, skirt-polyester, shirt-cotton, shirt-silk, shirt-polyester, tshirt-cotton, tshirt-polyester, sweater-cashmere, sweater-wool, sweater-cotton, sweater-polyester, shoes-leather, sneakers-leather, boots-leather, sneakers-textile, bag-leather, bag-textile, wallet-leather, jewellery-gold, jewellery-silver, jewellery-costume, watch-automatic, watch-gold, belt-leather, scarf-silk, scarf-wool, tie-silk, sunglasses. |

## pickup_today

**Pick up in a shop**

Use this when someone wants to buy online and collect in a shop, or asks what they can pick up in a city. It gives items in stock at boutiques that offer pickup, with the price, the sizes, the shop's street and its hours when known. The shop confirms when the order is ready. To find shops to visit, use boutique_directory.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `city` | string | no | The city the shops are in, e.g. 'Toronto': a place to shop, not the shopper's own location. |
| `query` | string | no | What to look for, in plain words: 'black loafers', 'Rick Owens jacket'. |
| `designers` | list of string | no | Designer or brand names, as they appear in results: 'Rick Owens', 'Chrome Hearts'. |
| `categories` | list of string | no | Kinds of item, e.g. 'Sneakers', 'Jackets', 'Bags'; take values from a search result's facets. |
| `department` | `women`, `men` | no | Only women's or only men's. |
| `sizes` | list of string | no | Sizes that must be in stock, as they appear in results: 'M', '42', 'US 10'. |
| `price_max` | number | no | Highest price to include, in the boutique's currency. |
| `limit` | integer | no | Items per page, default 12. |
| `offset` | integer | no | Items to skip; use next_offset from the page before. |

## designer_guide

**Designer guide: facts, stock and stockists**

Use this when someone asks about a brand by name: who owns it, where it is made, how its sizes run, or which shops carry it. It gives facts with their sources, how many items are in stock, the price range and links. For prices use price_check; for where to buy, use where_to_buy.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | The designer or brand: its name ('Chrome Hearts', 'Canada Goose') or its shopwithin.co slug ('chrome-hearts'). |
| `city` | string | no | A city, e.g. 'Toronto' or 'New York': adds the boutiques there that list the designer on their own sites. A place to shop, not the shopper's own location. |

## where_to_buy

**Where to buy it**

Use this when someone asks where to buy a designer, an item or a style code ('where can I buy Chrome Hearts', 'Rick Owens in New York'). It gives items in stock with the shop, the price and the page to buy, the shops in their city that carry the designer, and the designer's own stores when known. If nobody has it, it says so. For what it costs, use price_check.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `query` | string | yes | What to find: a designer ('Guidi'), a named item ('Rick Owens Ramones', 'Nike Mind slides') or a style code ('GR02V'). |
| `designer` | string | no | The designer or brand, when the query names only the item. |
| `city` | string | no | A city, e.g. 'Toronto' or 'Paris': stock from boutiques there, and the shops there that list the designer. A place to shop, not the shopper's own location. |
| `country` | string | no | A two-letter country code, e.g. 'US' or 'GB': only boutiques whose own delivery list names that country. |
| `size` | string | no | A size that must be in stock, as a shop labels it: 'M', '42', 'US 9'. |

## price_check

**Price check: what it costs right now**

Use this when someone asks how much something is, names a budget, or compares two designers ('how much is a Goyard tote', 'Moncler vs Canada Goose'). It gives how many are in stock, the lowest, middle and highest price, used against new, and the cheapest ones with links. Prices stay in each shop's money; 'about' marks a price turned into another. For one item's past prices, use price_history.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `query` | string | no | The designer and the item, in plain words: 'Chrome Hearts hoodie', 'Goyard tote', 'Jordan shoes under 500'. A price limit in the sentence is understood. Not needed when an item is named. |
| `designer` | string | no | The designer or brand, when the query names only the item. |
| `category` | string | no | The kind of item, e.g. 'hoodies', 'sneakers', 'bags', 'jewellery'. |
| `condition` | `pre-owned`, `new` | no | 'pre-owned': only items the boutique marked used, second hand or pre-owned. 'new': only items it did not mark that way. |
| `size` | string | no | A size that must be in stock, as a shop labels it: 'M', '42', 'US 9'. |
| `price_max` | number | no | The most to pay, in the boutique's own currency. |
| `url` | string | no | One item's shopwithin.co link, e.g. https://shopwithin.co/product/<boutique>/<words>/<id>, to hear what it costs at other shops. |
| `boutique_domain` | string | no | One item's boutique_domain from a result (with id). |
| `id` | string | no | One item's id from a result (with boutique_domain). |

## brands_like

**Similar brands: designers like this one**

Use this when someone asks for brands like one they know ('brands like Rick Owens'). It gives designers the same boutiques carry in the same kinds of items, closest first, with how many items are in stock. It works only for a designer in stock on within. To find items that look like one item, use similar_pieces.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | The designer or brand to start from: 'Rick Owens', 'Chrome Hearts', or its shopwithin.co slug. |
| `limit` | integer | no | How many to list, default 6. |

## compare_pieces

**Compare items side by side**

Use this when someone is choosing between two to four items, or asks which is cheaper or has their size. It gives each one's price, condition, sizes, shop, pickup and delivery, then what differs. It needs each item's shopwithin.co link. To compare two designers, use price_check.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `pieces` | list of object | yes | Two to four items, each as a url, or as boutique_domain and id. |

## price_history

**Price history: one item**

Use this when someone asks if one item's price is good, or if it was ever cheaper. It gives each price its boutique has asked since within first saw it, with the days, and says if today's is the lowest. It needs the item's shopwithin.co link. To test an old price printed beside a sale price, use discount_check.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | A shopwithin.co product page link, e.g. https://shopwithin.co/product/<boutique>/<words>/<id>. |
| `boutique_domain` | string | no | The item's boutique_domain from a search result. |
| `id` | string | no | The item's id from a search result. |

## designer_sales

**When a designer is marked down**

Use this when someone asks when a designer goes on sale, or how much it gets marked down. It gives how many items are marked down today, the middle and the biggest cut, and the same by month since our record began. It can not say what a shop will do next. For items on sale now, use on_sale.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | A designer or brand, e.g. 'Rick Owens'. |

## discount_check

**Is this discount real**

Use this when someone asks if a discount on one item is real. It gives the old price the shop prints, whether we saw the item offered at that price and on which days, and the lowest price we saw. It needs the item's shopwithin.co link. For all its past prices, use price_history.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `url` | string | no | A shopwithin.co product page link. |
| `boutique_domain` | string | no | The item's boutique_domain from a search result. |
| `id` | string | no | The item's id from a search result. |

## wait_or_buy

**Wait for a sale or buy now**

Use this when someone asks whether to buy a designer now or wait for a sale, in their size. It gives how many items are in that size today, how many are marked down, the lowest price, and past markdowns by month. It can not say what a shop will do next. For a designer's sale months alone, use designer_sales.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | A designer or brand, e.g. 'Rick Owens'. |
| `size` | string | no | The size, as the boutiques write it: 'M', '44', 'US 10'. |

## deals_finder

**Deals by budget, size and cut**

Use this when someone gives a budget, a size or a smallest discount and wants the best deals ('40% off or more in a medium, under $200'). It gives marked-down items, the biggest cut first, with the old price, the price now, the sizes and the page to buy. Cuts over 70% are left out. For one brand's sale, use on_sale.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `budget` | number | no | The most to pay, in the boutique's money. |
| `size` | string | no | A size as the boutiques write it: 'M', '42', 'US 10'. |
| `min_cut` | integer | no | The smallest markdown wanted, in percent, e.g. 30. |
| `designer` | string | no | A designer or brand, e.g. 'Rick Owens'. |
| `words` | string | no | Kind of item in plain words, e.g. 'boots' or 'wool coat'. |
| `limit` | integer | no | Items to return, default 12. |

## preowned_vs_new

**Pre-owned against new**

Use this when someone asks how much they save by buying a designer pre-owned instead of new. It gives the middle price of each from today's stock, how many there are, and the middle saving. For one item's price, use price_check.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | A designer or brand, e.g. 'Chrome Hearts'. |
| `words` | string | no | Kind of item in plain words, e.g. 'hoodie'. |

## money_rate

**Canadian dollars in your money today**

Use this when someone buying from a Canadian boutique asks what a price in Canadian dollars is in US dollars, pounds, euros or Australian dollars, or if today's rate is a good one. It gives the Bank of Canada's rate for the day and its middle over 30 business days. A card's own rate differs a little. Not for other currencies.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `currency` | `USD`, `GBP`, `EUR`, `AUD` | yes | The buyer's money: USD, GBP, EUR or AUD. |
| `amount` | number | no | A price in Canadian dollars to put in that money, e.g. 1000. |

## designers_in_size

**Designers in your size**

Use this when someone asks which brands have their size in stock, above all a size that is hard to find. It gives the designers with five or more items in that size today, most first, with links. For one designer in a size, use designer_in_size.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `size` | string | yes | A size as the boutiques write it: 'XS', 'M', '44', 'US 12'. |
| `limit` | integer | no | Designers to return, default 20. |

## designer_in_size

**A designer in your size**

Use this when someone asks if one designer has their size, or how fast that size runs out. It gives the items in stock in that size, and how many of the designer's items ran out in a size since our record began. For every brand in a size, use designers_in_size.

| Input | Type | Needed | What it is |
| --- | --- | --- | --- |
| `designer` | string | yes | A designer or brand, e.g. 'Guidi'. |
| `size` | string | yes | A size as the boutiques write it: 'M', '42', 'US 10'. |

## Starter prompts

| Prompt | What it starts |
| --- | --- |
| `find_in_my_size` | Find an item that is in stock in your size at independent boutiques, under a price if you give one. |
| `where_to_buy` | Who has a designer or an item in stock right now, and which boutiques stock it in a city. |
| `gift_ideas` | Gift ideas that are in stock at independent boutiques, for the person and the budget you give. |
| `shop_a_city` | The independent boutiques in a city, by kind, and which of them sell on within. |
| `what_is_my_size` | Your size in another country's system, or in one designer's own chart. |
| `price_at_my_door` | What one item on within costs delivered to your country, with delivery, duty and tax. |
