# Suits — tokens

Variables live in 4 collections. Use only semantic Theme colors in layouts; Primitives are hidden from publishing. Set modes on the root frame: Theme (Light/Dark), Platform (Desktop/Mobile). Import a variable with `figma.variables.importVariableByKeyAsync(key)`; inside the source file use `getVariableByIdAsync(id)`.

## Primitives

Collection id `VariableCollectionId:149:2` · key `f569b87d20ddf49fdd4ae9ae8d778574f01af322` · modes: Value (`149:0`) · hidden from publishing. Never bind these directly — they are values for Theme tokens.

| Name | Value | Key |
|---|---|---|
| `navy/950` | #07111F | `9ea78e82602b51346041bd96569499c96be52188` |
| `navy/900` | #0B1B33 | `05dda4524f62f206b38028253be98efb8eda87c9` |
| `navy/850` | #12223D | `c91ccdc6bb46934112bb1dcaffa3c86a23cbafb8` |
| `navy/800` | #0F172A | `6be468ebbb0427bf7b245386c74907632b2a8f70` |
| `navy/750` | #1C3150 | `acebf1835646f5ead14252ddd1d9c3df57ad06aa` |
| `navy/700` | #16315A | `3d7df6e8ac00d9822def5e227cc96a5d1bf5b45c` |
| `navy/500` | #2A4A7F | `278755ed1f0d33b686141caf0eb4779decdc6097` |
| `slate/500` | #2D549A | `28aa56f947056bf0fa16d7a2ffa02f1da5359853` |
| `slate/300` | #A3ACBB | `18609990b3aafc28c2186e15c398cc0a1c91168a` |
| `gold/700` | #8A6420 | `03e8ab2099f7f0c15aa30843d763376436df0bf0` |
| `gold/600` | #A87A2A | `e2a73e5c4087a69ed857ab22d11730a3c9075abc` |
| `gold/500` | #C8963E | `72f7f7a237a004c94684f23554f0ac320d055d19` |
| `gold/200` | #F1E3C4 | `e702363f3bc4e9be3a4c121b39e455807f2fcf18` |
| `gold/900` | #3A2E18 | `4cfba34268a53386da3d77eb84995810177ecc45` |
| `cream/50` | #F6F1E7 | `026d4278b065f069159a5da3f1020d5e69396870` |
| `cream/100` | #EBE3D2 | `f65bf6399a1f83b6d2255e7844457851d2ddd5f4` |
| `cream/200` | #D9D0BE | `27ff4705d143c82c33bfef1257405a14e83cc7df` |
| `cream/300` | #C2B79F | `d76f1948a180339a6dbaed8fe4208d82e295a572` |
| `white` | #FFFFFF | `bbb54de851a233ab112c07fcd22ede6e2317249c` |
| `green/700` | #256B4D | `6523007b3958de690ae30704fdc0e208f9830b20` |
| `green/600` | #2E7D5B | `184efecdd07cab73ee5726a74912c5b9564f7e7a` |
| `green/300` | #7CC4A1 | `c258ae4b652fbb96fafc4614f382321e087ce44d` |
| `green/100` | #E3F2EA | `949f96167f49cc603aa34c4c35a2769ec1800464` |
| `green/900` | #143A2A | `3f38533c3a7e9767bfb617f8777b2f55d7a9b63a` |
| `red/600` | #B3261E | `e08af80dd161ce529b3ed163d122234b70d8e0fd` |
| `red/300` | #F2A19A | `48a230216eeace70137ccab71930e94337e3d058` |
| `red/100` | #FBEAE8 | `73fd7e0acb052434077cb3acd6d78117b58db163` |
| `red/900` | #4A1C18 | `72bd43f4b409f93c2dc781ba9cfff589b722a029` |
| `gold/400` | #E2B04F | `bdb63e646c117087a6b8f57ae18aed5bc39e9bc7` |
| `navy/50` | #F5F7FB | `f7e49a7a6b77cc2d591b067d21bba5dcefe9373d` |
| `navy/100` | #E8EDF7 | `e7cb0e8870c600e69d2c5b1ec4d4ec5a56a85888` |
| `gray/200` | #E5E8EF | `59b15bd8413f58c301bf89d8a334edfbb84c9625` |
| `gray/300` | #CBD1DC | `58572cf4f3cd3dac7ee277040f34f71af91b8927` |
| `gray/500` | #5E6779 | `c903c19260d507f82734cfa02e4787d100a8875a` |

## Theme

Collection id `VariableCollectionId:149:31` · key `bd3fa8cca0074b2168ed1f2687a65d9ebaeffb6f` · modes: Light (`149:1`), Dark (`149:2`)

| Name | Light | Dark | Scopes | Description | Key |
|---|---|---|---|---|---|
| `text/primary` | → navy/800 | → cream/50 | TEXT_FILL | Main text, headings and values on surface/page and surface/card | `b29022abbb98cc9068e2c20f53666df1a6be7d37` |
| `text/secondary` | → gray/500 | → slate/300 | TEXT_FILL | Subtitles, meta, field labels, placeholder. Gray on light, slate on dark | `f6f01d07c96f5dfca8bd45b1d7e21b255e34868a` |
| `text/accent` | → navy/500 | → gold/500 | TEXT_FILL | Links (Log in), Skip for now, step labels. Navy/500 on light, gold on dark | `d6217ce5c2ab845af78d3a4cce5359e25370901a` |
| `text/on-brand` | → white | → white | TEXT_FILL | Text on navy surfaces: sidebar, hero panels, brand cards | `b008b6159de702c2f949b245cc9caff448d5217f` |
| `text/on-brand-accent` | → gold/400 | → gold/400 | TEXT_FILL | Gold eyebrow text on navy cards (RECOMMENDED FOR YOU) | `136c902e71ddcd7ee88d01573ef7d0d7e6985624` |
| `text/on-primary` | → white | → navy/900 | TEXT_FILL | Label on action/primary buttons | `f05a228d5486f8f3f5b9ee52a0b5693ef63abc21` |
| `text/on-accent` | → navy/900 | → navy/900 | TEXT_FILL | Label on gold buttons, logo mark letter, avatar initials | `16150491ac7a49e10042a584ae544e76f2cfb6f6` |
| `text/success` | → green/700 | → green/300 | TEXT_FILL | Positive deltas: +6 vs last week, On track | `899d1c1df71c9a5178a73a1f73d981d84da1ad38` |
| `text/error` | → red/600 | → red/300 | TEXT_FILL | Field error message, negative deltas | `0806f419ec54a299cce3a9ffd00604f4917b58eb` |
| `surface/page` | → white | → navy/950 | FRAME_FILL, SHAPE_FILL | Page background. White on light, deep navy on dark | `71974a053df5fcf997a7008879bfd38aebf1fdcb` |
| `surface/card` | → white | → navy/850 | FRAME_FILL, SHAPE_FILL | Cards, inputs, option cards, secondary buttons | `cd35f948bfefee6e083d6997fdc1282ac9f3eb1b` |
| `surface/subtle` | → navy/50 | → navy/750 | FRAME_FILL, SHAPE_FILL | Soft navy tint: muted panels, segmented control track, progress track | `ca4e3ac1711ad46c1d9940657734e488595a5ce5` |
| `surface/selected` | → navy/100 | → gold/900 | FRAME_FILL, SHAPE_FILL | Selected option card and chip background, light navy tint | `ed613a98b723e6030eb3f4fc3d222554ff4536e7` |
| `surface/brand` | → navy/900 | → navy/900 | FRAME_FILL, SHAPE_FILL | Recommended card, receipt, sidebar. Stays navy in both themes | `97e9ad5d2ff13efa75d5c6237c383f18af04cea6` |
| `surface/brand-raised` | → navy/700 | → navy/700 | FRAME_FILL, SHAPE_FILL | Active nav item, profile chip and dark badges on surface/brand | `03d0f50f8fb4ad29b492948c0c9354b5fef318af` |
| `border/default` | → gray/200 | → navy/750 | STROKE_COLOR | Hairline borders on cards, inputs, top bar and tab bar; dividers | `221eb3f494fd11cb38ce3f3d2bab0cb811c40acf` |
| `border/strong` | → gray/300 | → slate/500 | STROKE_COLOR | Stronger borders: hover outline, unselected radio and checkbox | `17f95770b82a724de482bcfd7a2f93202bf7969d` |
| `border/selected` | → navy/900 | → gold/500 | STROKE_COLOR | Selected option card, focused input. Navy on light, gold on dark | `618e65eb8894a73fc3146102778108ed5531f331` |
| `border/error` | → red/600 | → red/300 | STROKE_COLOR | Input in error state | `215fc91737537922d0bc559431da55a5bcee3a66` |
| `action/primary` | → navy/900 | → cream/50 | FRAME_FILL, SHAPE_FILL | Primary button fill (one main action per screen), selected chip, checked control | `4ff756f3e07c02d354362a6b846d007b1adb9add` |
| `action/primary-hover` | → navy/700 | → white | FRAME_FILL, SHAPE_FILL | Primary button hover | `ee47f700ea1c01b09b07e660e9656387e8fb86f9` |
| `action/accent` | → gold/400 | → gold/400 | FRAME_FILL, SHAPE_FILL | Gold logo mark, avatar, step progress fill, accent buttons on navy | `6f716bd1828c431fcf853dcc19d2afe1877b3d5f` |
| `action/accent-hover` | → gold/500 | → gold/500 | FRAME_FILL, SHAPE_FILL | Gold button hover | `984f44782f3c50412750088cc12ce0b5b55378d9` |
| `status/success-bg` | → green/100 | → green/900 | FRAME_FILL, SHAPE_FILL | Success badge (Score 85) background | `ced2dfde818b2d65ae62ddcb6d354c4e9a77626f` |
| `status/error-bg` | → red/100 | → red/900 | FRAME_FILL, SHAPE_FILL | Error badge background | `a9a083cec78098f10e97f3ff8b53724af97e5d4a` |
| `icon/default` | → navy/800 | → cream/50 | SHAPE_FILL, STROKE_COLOR | Icons on light surfaces | `876944fd5a4cb60a3d7be2dd26c6fd8b0bd2eab5` |
| `icon/muted` | → gray/500 | → slate/300 | SHAPE_FILL, STROKE_COLOR | Inactive tab icons, secondary icons, trailing chevrons | `db5525a19700c7e8af77d273a6fb0217783cef43` |
| `icon/on-brand` | → white | → white | SHAPE_FILL, STROKE_COLOR | Icons on navy surfaces and primary buttons | `5acf20dd76259452d4b46200e9a1e16f876b82a0` |

## Layout

Collection id `VariableCollectionId:149:60` · key `d3010f3a2d6ba333b6f4c9a699c8ed1b80410cdc` · modes: Value (`149:3`)

| Name | Value | Scopes | Description | Key |
|---|---|---|---|---|
| `space/0` | 0 | GAP | Spacing 0px: padding and gap in auto layout | `3e9dbf9da8c75bf3d5dfd39cfaf495b752900d62` |
| `space/2` | 2 | GAP | Spacing 2px | `1398e1fe875d8bac8d41f26f6810d0bafe59cdb7` |
| `space/4` | 4 | GAP | Spacing 4px | `a730f6897314f8155bbeca130288248d82f6f72f` |
| `space/8` | 8 | GAP | Spacing 8px | `49b83b2757681880ab13270daf70ca8346a7c7a4` |
| `space/12` | 12 | GAP | Spacing 12px | `525768dc514a8dd1ef33a5e8b2cc6a9fe46a1538` |
| `space/16` | 16 | GAP | Spacing 16px | `d9b57c69c5e4d33e67418877a0e65b49bd972d0c` |
| `space/20` | 20 | GAP | Spacing 20px | `8c18b525ebb5e14afca2f287982c796a8ceb5ed0` |
| `space/24` | 24 | GAP | Spacing 24px | `3e7982005cd9c15a2fee9b5587421b9af9ce5bff` |
| `space/32` | 32 | GAP | Spacing 32px | `2f892c4cd587396b05ee775686687b574c6444e3` |
| `space/40` | 40 | GAP | Spacing 40px | `67b1fda69ecab6be97792972198105892b9e852b` |
| `space/48` | 48 | GAP | Spacing 48px | `3268bd47cb11c65c2934c2496ac5b630f7fe7927` |
| `radius/xs` | 6 | CORNER_RADIUS | Checkbox box corners | `6722dadbeb4f6d44c4085d8b577762bcff513298` |
| `radius/sm` | 8 | CORNER_RADIUS | Small tiles, progress bars | `e176653ca92ab131da6d0084cd3b035f5b36f0ed` |
| `radius/md` | 14 | CORNER_RADIUS | Controls: buttons, inputs, option cards, nav items, profile chip | `6f7438445fd4ec3b1052d39b4a0fd039bf533878` |
| `radius/lg` | 20 | CORNER_RADIUS | Cards and panels | `342e76cc670ae44644309ad8e39f3a8d1d3cf4b7` |
| `radius/full` | 999 | CORNER_RADIUS | Pills: chips, badges, avatars, switch | `90ad9e0feb0ae4df4bc24266edfe98a597b36bb6` |
| `size/control-s` | 32 | WIDTH_HEIGHT | Small control height | `e251be097eab005e51c6da75e010f3fe2c85ff7e` |
| `size/control-m` | 40 | WIDTH_HEIGHT | Medium control height: toolbar buttons, chips, back button | `473565bd7b1a0474bc017b646883b2214923e9e4` |
| `size/control-l` | 48 | WIDTH_HEIGHT | Large control height: main buttons, inputs, nav items | `4357c9dcb0e04743dafc0c7691cc386a9f48104d` |
| `size/icon-s` | 16 | WIDTH_HEIGHT | Icon in badges | `1c5ef54c34a5a9eaf0be8b89003a7d7aa8e5471b` |
| `size/icon-m` | 20 | WIDTH_HEIGHT | Default icon size, checkbox, radio | `e39eb4d35076174d480bb31aeac563b8499f17d6` |
| `size/icon-l` | 24 | WIDTH_HEIGHT | Large icon, switch height | `9c069b9129acd1b1d2c040c641613922e3eeaaa4` |
| `stroke/default` | 1 | STROKE_FLOAT | Outline of cards, inputs, secondary buttons | `87460855a6dc632369c946958a839f5b595594ee` |
| `stroke/strong` | 2 | STROKE_FLOAT | Focused/selected outline, radio and checkbox | `01737c4978f185e18154b82e390469679ec8fb35` |

## Platform

Collection id `VariableCollectionId:192:5` · key `a08976aad0b104ca8a647612e6100b793aff7bb7` · modes: Desktop (`192:0`), Mobile (`192:1`). Set the mode on the screen frame.

| Name | Desktop | Mobile | Scopes | Key |
|---|---|---|---|---|
| `type/display/size` | 56 | 36 | FONT_SIZE | `3cc3ecc9095c838acc14820630e100715a613cc9` |
| `type/display/line-height` | 64 | 44 | LINE_HEIGHT | `dc09b352b0c6d254b2c083d52449d8a6be611bed` |
| `type/h1/size` | 36 | 28 | FONT_SIZE | `ae95a57ca0a3e752ffa94cda867827a4dea3e1fb` |
| `type/h1/line-height` | 44 | 36 | LINE_HEIGHT | `a9753d542cf1c03a74dbda5aef28652374870c4c` |
| `type/h2/size` | 28 | 24 | FONT_SIZE | `b611744ade9c91cd03f18ea6d8a09f8c699bc797` |
| `type/h2/line-height` | 36 | 32 | LINE_HEIGHT | `c500316191309b21d7fd487f77d30bd534990b00` |
| `layout/page-margin` | 48 | 20 | GAP | `9d68b435337dfad817ae0de7d9c0dd1291336b3a` |
| `layout/section-gap` | 24 | 20 | GAP | `8b1ebd99e43f5ad33bb3a8b57cfc1ec0ece8a593` |

## Text styles

Apply with `await text.setTextStyleIdAsync(id)` (local) or `figma.importStyleByKeyAsync(key)`. Display, H1 and H2 sizes come from the Platform mode.

| Style | Font | Size / line height | Letter spacing | Use | Key |
|---|---|---|---|---|---|
| Display | Inter Bold | 56/64 desktop · 36/44 mobile | −2% | Marketing and hero headlines (rare in the app) | `abacf31d682047621c1b8830fead1ddf620d2d58` |
| Heading/H1 | Inter Semi Bold | 36/44 · 28/36 | −2% | Screen title (Good morning, Alex), big metric values in stat cards | `1a34ee7966e24a2f9af8ea7d5ce03b061c76f5ba` |
| Heading/H2 | Inter Semi Bold | 28/36 · 24/32 | −2% | Form and card titles: Create your account, question text, hero card title | `372afeb5fe834004b194336fa772c5878c1e7455` |
| Title | Inter Semi Bold | 18/24 | 0% | Card section title: Your skills, Recent sessions, Focus skills | `8117726880f13b82550cb4a0d845966c5182a2d1` |
| Body/L | Inter Regular | 16/24 | 0% | Main paragraph text, input value, option title | `c1955dca0433e52bd2044ed6cecd7343b895da78` |
| Body/M | Inter Regular | 14/20 | 0% | Secondary text: stat labels, meta lines, helper text | `de5483461d8fab0fbdca28f0aac694ee596985c4` |
| Label | Inter Semi Bold | 15/20 | 0% | Buttons, nav items, segmented control, list item titles | `3afa9e6d86900ab56d7994fb56dcd951266c7005` |
| Caption | Inter Medium | 12/16 | 0% | Badges, chips meta, step counter, deltas | `ae8d2b2856234ec88ce6e4df8e5e9380f83202a7` |
| Overline | Inter Semi Bold | 12/16 | 8%, caps | Eyebrow labels: RECOMMENDED FOR YOU, WHY THIS QUESTION | `04a40b1a4267348595a02d88e20606058678a22d` |

## Effect styles

| Style | Use | Key |
|---|---|---|
| Elevation/Raised | Floating card over a hero panel (score preview on auth screens) | `59cea9972fe7e183897abca3524c8c82f1f70699` |
| Focus/Ring | Keyboard focus ring on buttons, inputs, option cards | `7ebbfe390829ee6ef0a29af9d0d584890f278b2d` |
