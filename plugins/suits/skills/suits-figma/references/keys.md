# Suits — component keys

Source: Figma file `X5edmJw6NnG64psO3ee7s7` (UI-UX), one page per component.

How to insert:
- In another file (library published): `const set = await figma.importComponentSetByKeyAsync(setKey)` and pick the variant by name, or `await figma.importComponentByKeyAsync(variantKey)` for one variant. Then `.createInstance()`.
- Inside the source file: `(await figma.getNodeByIdAsync(nodeId))` and pick from `.children`.
- Set properties with `instance.setProperties({...})`. Text/boolean/instance-swap keys have a `#id` suffix: find them by prefix in `instance.componentProperties`.
- Components starting with `_` are private building blocks: never insert them directly.

| Component | Node id | Set / component key |
|---|---|---|
| Logo | `151:10` | `d79463f207e4f08dcbbdb8e0e7105f45f7029c51` |
| Mascot | `278:91` | `4a99a74647adabe3795e8c8260a2621659e258ff` |
| Heading (flow annotation) | `296:135` | `cf5fc6387a88f0cc60f5014f7e01a7ed3820d9e5` |
| Note (flow annotation) | `296:136` | `43a56162a0a7655353eac0c873c94d3f4396cedf` (component) |
| Button | `152:146` | `e8668e68e67f86142071e3c83b6027301301d5cb` |
| Input | `153:62` | `9e57f6ceec93fe2e45da4dc379fe48559ea84e38` |
| Segmented control | `155:17` | `176927fbe721069b0d1baf827a2b8ae5036021ae` |
| Checkbox | `156:15` | `6faf17ce4e4a5def745b2c01b86c2c619dd4b913` |
| Radio | `157:11` | `24d197a025deb1104dce5790f24e840398d467ed` |
| Switch | `158:10` | `cf5c7afbff5c018dfbb8d8932f48eb4b9b5a0564` |
| Option card | `159:50` | `8467c37f6208b917433dca69977b90925cf0bc09` |
| Chip | `160:10` | `2bae4fbdaff41dce1fb19e36116bd7987e096952` |
| Badge | `161:22` | `15fcfe9202c93871c476863003a46db55f39fe72` |
| Avatar | `162:6` | `1cddeaad972f1b62c6f26d8bded809a538e809fc` |
| Progress bar | `165:35` | `e663edd4dc7ac8cfbc1089b7ab4c5790d446787d` |
| Skill meter | `166:18` | `ab008f311abb4e5b694262dead777eb8db3b1a3e` (component) |
| Step progress | `167:32` | `2f1e0553528e605913a4e0c6c70254f1c82f799b` |
| Stat card | `168:14` | `1c26e04ba1e4e9c4fed056f13e041cb83fb7caa4` |
| Nav item | `169:11` | `46e0ffca43a500af71d77c32a7936aaaf63ea81f` |
| Profile chip | `170:5` | `4f0f99a2c61b7d6eac621f129e0e0c9badc5f239` (component) |
| Sidebar | `171:148` | `ed6605b926c826dac23d06cd62f3569f8878ed6d` |
| Session row | `172:71` | `8a9b2c23d5d9adbf7c6e94c10ad56425f7927023` |
| Divider | `173:8` | `898ab464aa0b03cd0a5a57b217ceeba66bfbfcad` |
| Top bar (mobile) | `194:22` | `103dfce38d69670a7c74c38f7396f1d90e02b475` |
| Tab bar (mobile) | `193:92` | `44fa2503e21ffef2e3fde930e5f763853f05985a` |
| _Segment item (private) | `155:6` | `b77d84daed9a980f8bac814a19ccf9f81d73f003` |
| _Step segment (private) | `167:4` | `07e6558793807168a3b32b23a65f54d01be55f01` |
| _Tab item (private) | `193:11` | `0e851624be47fff48d3c13cc67e869e936174c84` |

---

## Logo

Tie wordmark: "Suits" in Inter Bold 28 where the letter i is a gold tie (knot = the dot, blade = the stem). Wordmark only: no icon, no tile, so it never reads as a button. On light (navy letters) is the default on white, subtle and card surfaces (sidebar, Top bar, auth panels); On dark (white letters) only on `surface/brand` navy. Never recolor the tie, never replace it with a normal i, never put the logo in a filled square, circle or pill. Height 36.

| Property | Type | Values / default |
|---|---|---|
| Theme | VARIANT | On dark / On light |

| Variant | Key |
|---|---|
| Theme=On dark | `a1ea188bc417180318808514adf713bd809edcd4` |
| Theme=On light | `01ea61e990b5d2223c06f33b020f2978625a7a95` |

## Mascot

Lex the owl. Welcome, success, waiting and empty moments. One per screen, never on `surface/brand`, scale proportionally (mobile 96–160 wide, desktop panels 200).

| Property | Type | Values / default |
|---|---|---|
| Pose | VARIANT | Hi / Celebrate / Thinking |

| Variant | Key |
|---|---|
| Pose=Hi | `2e53c878985c955a4381fe491dd44e473f19f439` |
| Pose=Celebrate | `985420a029b580b2685aa7b7c85f11ac2283b93f` |
| Pose=Thinking | `083f5098844fab7fc2f4ba92ba7efadb6ff8dc32` |

## Heading (flow annotation)

Flow pages only. Size=XL section header, L lane title (one screen wide), M screen label (480 wide, Title + When line).

| Property | Type | Values / default |
|---|---|---|
| Size | VARIANT | XL / L / M |
| Title | TEXT | "A1 · Screen name" |
| Subtitle | TEXT | "When: …" (XL: description; L: not shown) |

| Variant | Key |
|---|---|
| Size=XL | `0b0d93a5d28b212b6c5ae8a1a171283350aea610` |
| Size=L | `fad63479b671803e60d05ef2356f3a30348a25b9` |
| Size=M | `e3c180cf1b2fced832ba95b319bf19fe3530e0ad` |

## Note (flow annotation)

Note under a screen on a flow page, 320 wide. Single component, key `43a56162a0a7655353eac0c873c94d3f4396cedf`.

| Property | Type | Values / default |
|---|---|---|
| Label | TEXT | "Note" (or "Fixed") |
| Text | TEXT | what matters and why |

## Button

Primary (navy) = the one main action of a screen or form. Accent (gold) = main action on a navy surface. Secondary (outline) = all other actions: Back, Skip, Hint, Exit, Edit profile, Continue with Google. Size L 48 for forms and page headers, M 40 for toolbars and inline actions.

| Property | Type | Values / default |
|---|---|---|
| Variant | VARIANT | Primary / Accent / Secondary |
| Size | VARIANT | L / M |
| State | VARIANT | Default / Hover / Focus / Disabled |
| Label | TEXT | "Button" |
| Show icon left | BOOLEAN | false |
| Icon left | INSTANCE_SWAP | default Arrows/Arrow Left |
| Show icon right | BOOLEAN | false |
| Icon right | INSTANCE_SWAP | default Arrows/Arrow Right |

| Variant | Key |
|---|---|
| Variant=Primary, Size=L, State=Default | `5b2a048d3ac1873fc4d2f58898228440dde05008` |
| Variant=Primary, Size=L, State=Hover | `b47858ff7480cef051c19274016a770adf9812a5` |
| Variant=Primary, Size=L, State=Focus | `afda52f859d7b0f13432f9e5803ce371bb6f6ffa` |
| Variant=Primary, Size=L, State=Disabled | `494ac6bdc57963283303b1b3d2800f8a82b61925` |
| Variant=Primary, Size=M, State=Default | `4b7f0f6e7c88fd2247de8aeac6f4c6aecc4b4598` |
| Variant=Primary, Size=M, State=Hover | `f3276629b11420c37c2f92f74ad2e0dbb592dfdb` |
| Variant=Primary, Size=M, State=Focus | `1c7747fb48896332d5a4fdfe865377487e517579` |
| Variant=Primary, Size=M, State=Disabled | `b477594bb66c46166a7cc6b2d76b35d53e678cf0` |
| Variant=Accent, Size=L, State=Default | `936ad29d5c02fea23f087cec059388e52543bb62` |
| Variant=Accent, Size=L, State=Hover | `69cfb9289a90f24644f263ec1566204a9bb6d6c9` |
| Variant=Accent, Size=L, State=Focus | `fcac9ec0e2cd6d830b7a4816e97e4c6a91134f8c` |
| Variant=Accent, Size=L, State=Disabled | `b320c459b402ce4b1d0397f3a1f8b3f1498fd27d` |
| Variant=Accent, Size=M, State=Default | `7bd0ee44221e6f48b674f7979429240cf848cdcc` |
| Variant=Accent, Size=M, State=Hover | `4578ae9b0b89a6dad2992fd55200810eac7d9344` |
| Variant=Accent, Size=M, State=Focus | `4e6b0109b067fd464b0891ff268fb4dc322845ab` |
| Variant=Accent, Size=M, State=Disabled | `3dd51fc763ffaddc6eb64aefff616828c2edc918` |
| Variant=Secondary, Size=L, State=Default | `84cfca5e32e3fd9ea9174257782257a6e0d2b00e` |
| Variant=Secondary, Size=L, State=Hover | `92a7edf3f3950012954cb00bbe1e75c3cc6692c0` |
| Variant=Secondary, Size=L, State=Focus | `e63f489c85a9741060998ccb1c1cd91b813487a0` |
| Variant=Secondary, Size=L, State=Disabled | `ed9e40ac45661b863affd16d61edf0f3b21c791b` |
| Variant=Secondary, Size=M, State=Default | `8681207c022e61abdfa30f5bb76f765b2d04b068` |
| Variant=Secondary, Size=M, State=Hover | `26459b1dfa73b6f0f73653b9e29c28cf87595913` |
| Variant=Secondary, Size=M, State=Focus | `3655ea73ad10b0f651bb78303a52c7ae695c58a0` |
| Variant=Secondary, Size=M, State=Disabled | `12fc8ccdf6b056f4113cd4caa335953ea6ead5d9` |

## Input

Text field with label, optional helper/error text and optional trailing action (Show for passwords). Filled=False shows placeholder color, Filled=True shows entered value. Stretch with Fill width inside forms.

| Property | Type | Values / default |
|---|---|---|
| State | VARIANT | Default / Hover / Focus / Error / Disabled |
| Filled | VARIANT | False / True |
| Label | TEXT | "Label" |
| Value | TEXT | "Placeholder" |
| Helper | TEXT | "Helper text" |
| Trailing | TEXT | "Show" |
| Show label | BOOLEAN | true |
| Show helper | BOOLEAN | false |
| Show trailing | BOOLEAN | false |

| Variant | Key |
|---|---|
| State=Default, Filled=False | `ac5a3770fdc3cf4fcfae36a2a86cf23bf107558a` |
| State=Default, Filled=True | `d464ceba14055f17df76dbcf4c3324235418b39a` |
| State=Hover, Filled=False | `ce25f4fc6fc561e73da4ad51c6bad09171d1cf0e` |
| State=Hover, Filled=True | `67b09f8b090cf080be8f92c03a727ee0d3c64a4b` |
| State=Focus, Filled=False | `4e0712c50f0a828d66d592b1c94b1a9631187727` |
| State=Focus, Filled=True | `286b8523f942924cbd45272b91396fe654c76240` |
| State=Error, Filled=False | `0b2062a2a7614d89aad894bf8b3a16a30a5d114c` |
| State=Error, Filled=True | `4f150852ef5d33930a093b2371c58678f85cf0fc` |
| State=Disabled, Filled=False | `05e41f2c9c3941df540103321fe48a8e228ab179` |
| State=Disabled, Filled=True | `5710fe9510527aa39f2ed2d7db3b274720125040` |

## Segmented control

Two-option switch between sibling views: Sign up / Log in, Monthly / Yearly. Width fills the form column.

| Property | Type | Values / default |
|---|---|---|
| Selected | VARIANT | First / Second |

Exposed nested instances: `segment-1`, `segment-2` → property `Label`.

| Variant | Key |
|---|---|
| Selected=First | `456455bb5480cffae6f50589379c475b92770945` |
| Selected=Second | `5f9b93aa7bb3f291fe76bb38634edd362facceda` |

## Checkbox

20 px checkbox for multi-select. Mostly used inside Option card (Control=Checkbox); standalone only next to a text label (Remember me).

| Property | Type | Values / default |
|---|---|---|
| Checked | VARIANT | False / True |
| State | VARIANT | Default / Hover / Disabled |

| Variant | Key |
|---|---|
| Checked=False, State=Default | `ff71265bd2e40703a3820a5f882a317c1753798f` |
| Checked=False, State=Hover | `e47769b5c82a9a645208df2efb169932f6ef5807` |
| Checked=False, State=Disabled | `3e4554267a983bdce42844c66d42d497afd9746b` |
| Checked=True, State=Default | `5233b16ae8db7af41e5992a609bf3d7933429c6f` |
| Checked=True, State=Hover | `bfcdcae3a56da73a40ff2e87b0869051e8973f55` |
| Checked=True, State=Disabled | `f470c9a973bf6fbcd28f93b4837941bf0ddfb3f9` |

## Radio

20 px radio for single choice. Used inside Option card (Control=Radio).

| Property | Type | Values / default |
|---|---|---|
| Selected | VARIANT | False / True |
| State | VARIANT | Default / Hover / Disabled |

| Variant | Key |
|---|---|
| Selected=False, State=Default | `c76f0fbd099cbbe5173e81f368b6cafedde80018` |
| Selected=False, State=Hover | `ba5467525f028697bdcd372b45d3cba82eee157a` |
| Selected=False, State=Disabled | `840040a41eaa05a5c968959816698cfb9e73dd3b` |
| Selected=True, State=Default | `6172e9ec7ae1a4dc7835c220e8e17efa25fccc80` |
| Selected=True, State=Hover | `fb8a256142d4d85a297375c52d5f399a7036fc83` |
| Selected=True, State=Disabled | `fda8abcb190bd5934b1ef94d1b509ae3acd33caf` |

## Switch

On/off toggle for settings that apply immediately (notifications, reminders). 44×24.

| Property | Type | Values / default |
|---|---|---|
| On | VARIANT | False / True |
| State | VARIANT | Default / Disabled |

| Variant | Key |
|---|---|
| On=False, State=Default | `656417ecafb6fa8b055ddae8f83f266319c0f3e2` |
| On=False, State=Disabled | `51dadcaba7c49676c298a757d864325e623b5531` |
| On=True, State=Default | `defd815263125edcb0680f27d020c767a3be6f05` |
| On=True, State=Disabled | `4c958c659a2777a520af028ae704212a2f530342` |

## Option card

Selectable card with a Radio (single choice: role, assessment answers) or Checkbox (multi-select: focus areas). Fill width; stack with gap space/12.

| Property | Type | Values / default |
|---|---|---|
| Control | VARIANT | Radio / Checkbox |
| Selected | VARIANT | False / True |
| State | VARIANT | Default / Hover |
| Title | TEXT | "Option title" |
| Description | TEXT | "Short supporting description" |
| Show description | BOOLEAN | true |

| Variant | Key |
|---|---|
| Control=Radio, Selected=False, State=Default | `cef82665ec1137f6236589bcde44b62435420824` |
| Control=Radio, Selected=False, State=Hover | `c407bbfcadd418b624cc10902f8cec33d48223bd` |
| Control=Radio, Selected=True, State=Default | `bc7da471912660a35f25214ccb5695c5b6933729` |
| Control=Radio, Selected=True, State=Hover | `168038e54a78a4e770957289840c170d53d9e233` |
| Control=Checkbox, Selected=False, State=Default | `c075620ae219824ed3f45c02e7684d420371db1c` |
| Control=Checkbox, Selected=False, State=Hover | `26bf86a0146d37d85fc3b1445ffd5e971dc28c7f` |
| Control=Checkbox, Selected=True, State=Default | `e48f1803339d78238bdff3327a525b61904b608e` |
| Control=Checkbox, Selected=True, State=Hover | `4781495095e0ed7989d50f97b4a590a940d0ce21` |

## Chip

Pill for a skill, practice area or filter. Selected=True (navy) = chosen; Selected=False = neutral option. Height 40, wraps with gap space/8.

| Property | Type | Values / default |
|---|---|---|
| Selected | VARIANT | False / True |
| State | VARIANT | Default / Hover |
| Label | TEXT | "Chip" |

| Variant | Key |
|---|---|
| Selected=False, State=Default | `d613c5d61f345ac1326163e64adf67255c652671` |
| Selected=False, State=Hover | `f674706d7bab06513850efd74dec3c359a370cb8` |
| Selected=True, State=Default | `4fe4d5e9e80e38a9f715f32832c4ab06fc5de4e5` |
| Selected=True, State=Hover | `233121f530ad073f04b058d34f03eab1e7257c5c` |

## Badge

Read-only label. Gold: category/difficulty (Logical reasoning, AI feedback, Coming soon). Neutral: secondary meta (Difficulty: medium). Success: scores (Score 85). Error: negative status. Brand: meta on navy cards (15 min, Intermediate).

| Property | Type | Values / default |
|---|---|---|
| Tone | VARIANT | Gold / Neutral / Success / Error / Brand |
| Label | TEXT | "Badge" |
| Show icon | BOOLEAN | false |
| Icon | INSTANCE_SWAP | default Status/Clock |

| Variant | Key |
|---|---|
| Tone=Gold | `fe74f61294b6a531bcf8fc478164db32aabcaa82` |
| Tone=Neutral | `9d9e2b3bdd4c9891ab1f9098116bd0a9688d8e52` |
| Tone=Success | `cab945ecb56cd6d6aea729db6f6fa77fb35ee73b` |
| Tone=Error | `9a4726bdd33ac88dc396ddc6ffbc611ad7a725e4` |
| Tone=Brand | `0481f344e884690e719806916f7480640a210a57` |

## Avatar

User initials in a circle. Size=S (40) gold, inside Profile chip and Top bar. Size=L (96), top of the Profile card.

| Property | Type | Values / default |
|---|---|---|
| Size | VARIANT | S / L |
| Initials | TEXT | "AM" |

| Variant | Key |
|---|---|
| Size=S | `2ea31930bf423590f9d35c78f3d4e17c6a1e72c8` |
| Size=L | `fe6227aeacaf9659f162983bfb8687286da4cebb` |

## Progress bar

8 px track with a gold fill. Pick the Value closest to the real number (0–100, step 10). Fill width keeps the proportion.

| Property | Type | Values / default |
|---|---|---|
| Value | VARIANT | 0 / 10 / 20 / 30 / 40 / 50 / 60 / 70 / 80 / 90 / 100 |

| Variant | Key |
|---|---|
| Value=0 | `cd941d91679325458efc68b3afed6f2299cbca60` |
| Value=10 | `3f24ba6b486054627846408982cd61053ddd0bfd` |
| Value=20 | `e2a3bd8db8e72b0b7e4a49892cdc79324d963a31` |
| Value=30 | `847aae5c152c917f78e3bc3258e3010249865b9f` |
| Value=40 | `d2d0fb36be01490bd51395acbdb9da8ce5715eb7` |
| Value=50 | `8201841e4118a7eb723dbad5437d29564d1723e5` |
| Value=60 | `da1cb678942c0c1676cc4104a6cdd90e4a4138b1` |
| Value=70 | `34fb5b2e495fa37b3531e6ba89b964357aaddaa7` |
| Value=80 | `4567de375c321a89149574b5ea5e59424d82277a` |
| Value=90 | `e24293d64eb4beaf05d03441a734102558e242d5` |
| Value=100 | `32d9a18bb0848cfcde200bf0ea4a0cbc0041b47a` |

## Skill meter

Named score with a progress bar: Your skills, Your level so far, Weekly goals. Single component, key `ab008f311abb4e5b694262dead777eb8db3b1a3e`.

| Property | Type | Values / default |
|---|---|---|
| Label | TEXT | "Credibility" |
| Value | TEXT | "86/100" |

Exposed nested instance: `bar` → property `Value` (round the score to 10).

## Step progress

Segmented progress for linear flows. Steps=5: onboarding (header "Step N of 5" + "Skip for now"). Steps=12: assessment (Show header off).

| Property | Type | Values / default |
|---|---|---|
| Steps | VARIANT | 5 / 12 |
| Counter | TEXT | "Step 1 of 5" |
| Skip label | TEXT | "Skip for now" |
| Show header | BOOLEAN | true |
| Show skip | BOOLEAN | true |

Exposed nested instances: `step-1` … `step-N` → property `State` (Done / Todo).

| Variant | Key |
|---|---|
| Steps=5 | `9f173b3f8ef2040a000a32160b8c6bc6dcc5eca2` |
| Steps=12 | `90d52188864b964c1a8c9c9b76abc90dc83bf031` |

## Stat card

KPI card: label, big Inter Semi Bold value, colored delta. Rows of 3–4 on desktop, 2-column grid on mobile.

| Property | Type | Values / default |
|---|---|---|
| Trend | VARIANT | Positive / Negative / Neutral |
| Label | TEXT | "Average score" |
| Value | TEXT | "82" |
| Delta | TEXT | "+6 vs last week" |
| Show delta | BOOLEAN | true |

| Variant | Key |
|---|---|
| Trend=Positive | `cb945f1a569f87e4c29f324b507e395b0d3356ab` |
| Trend=Negative | `5b38cd782759938195afeb0ee55d77d5e9ef1810` |
| Trend=Neutral | `1480847747978ae20812e2f018e7257a0e3852b8` |

## Nav item

Sidebar navigation row on the white Sidebar: Navigation/* icon + label. Default and Hover: `text/secondary`, `icon/muted`; Active: `surface/selected`, `text/primary`, icon `action/primary`. Normally used through Sidebar.

| Property | Type | Values / default |
|---|---|---|
| State | VARIANT | Default / Hover / Active |
| Label | TEXT | "Home" |
| Icon | INSTANCE_SWAP | Navigation/Home (set per item; recolor the icon vector after swapping) |

| Variant | Key |
|---|---|
| State=Default | `8a3c3f68853f7c057f3e4dea3b0cce5d11d98640` |
| State=Hover | `a2a6575c45d4a6e4ff70f137e1fa696b4168abf1` |
| State=Active | `c85f9026cc3a70a4fb1663fe84f4091d1bb31fae` |

## Profile chip

Signed-in user at the bottom of the Sidebar. Single component, key `4f0f99a2c61b7d6eac621f129e0e0c9badc5f239`.

| Property | Type | Values / default |
|---|---|---|
| Name | TEXT | "Alex Morgan" |
| Role | TEXT | "Law student · LSAT" |

Exposed nested instance: `avatar` → `Initials`.

## Sidebar

Desktop app navigation, 280×1024, white (`surface/page`) with a 1 px right border: Logo On light, 5 Nav items with Navigation/* icons, Profile chip (`surface/subtle`) at the bottom. Left edge of every desktop in-app screen, height Fill.

| Property | Type | Values / default |
|---|---|---|
| Active | VARIANT | Home / Practice / Progress / Library / Profile |

Exposed nested instance: `profile` → Name, Role, Initials.

| Variant | Key |
|---|---|
| Active=Home | `50175e1efcb841a56d5859a6772adccc541d6a35` |
| Active=Practice | `68cd5f88b875e0be016d07ce0a666f13fcf4de53` |
| Active=Progress | `f2e45b8059136071d3d6bf134e4c9f191ba08114` |
| Active=Library | `e9038c648c1a717f18ad3e6bf65e715a2581a348` |
| Active=Profile | `5b2400f7c619354515e71b015db7e6ff59cf898f` |

## Session row

One past practice session: title, date · duration, score badge. Last=True on the final row (no divider).

| Property | Type | Values / default |
|---|---|---|
| Last | VARIANT | False / True |
| Title | TEXT | "Opening statement: contract dispute" |
| Meta | TEXT | "Yesterday · 12 min" |
| Show badge | BOOLEAN | true |

Exposed nested instance: `badge` → Tone, Label.

| Variant | Key |
|---|---|
| Last=False | `ce8e421b1dc8535d076bb0e137d6673c16ebd78f` |
| Last=True | `c7a84ca0a5d87e931e16d4e79fde8f9eae831b28` |

## Divider

1 px rule in border/default. With label=True: "or continue with" on auth screens. With label=False: separate groups inside cards.

| Property | Type | Values / default |
|---|---|---|
| With label | VARIANT | True / False |
| Label | TEXT | "or continue with" |

| Variant | Key |
|---|---|
| With label=True | `f1ddaf178c9d22cd196979a286aebe84272dd2b6` |
| With label=False | `7dcffb27280a7548323c7bcdf33e647219c07bb1` |

## Top bar (mobile)

Mobile header, Fill width of the screen (375 on new screens, 390 on older ones). Type=Brand: logo + avatar on tab-root screens. Type=Back: back button + title + optional Secondary M action (Exit, Save, Retake). The action is a nested Button: set its Label (it shows "Button" otherwise). Keep the title to one line on 375 (about 20 characters).

| Property | Type | Values / default |
|---|---|---|
| Type | VARIANT | Brand / Back |
| Title | TEXT | "Title" |
| Show action | BOOLEAN | true |

Exposed nested instances: `avatar` (Brand) → Initials; `action` (Back) → Button Label.

| Variant | Key |
|---|---|
| Type=Brand | `76861e75daa0b2d5a5c7b452ce412516e9eccd31` |
| Type=Back | `2abfde957641bd6719c50eeeabcd48af6ff064c5` |

## Tab bar (mobile)

Mobile bottom navigation with the same 5 sections as Sidebar. Fill width of the screen (375 on new screens), pinned to the bottom. White bar (`surface/card`) with a 1 px top border; each tab shows a Navigation/* icon above a Caption label. Active tab: icon `action/primary`, label `text/primary`; others: `icon/muted`, `text/secondary`. Icons are already set per tab in every variant.

| Property | Type | Values / default |
|---|---|---|
| Active | VARIANT | Home / Practice / Progress / Library / Profile |

| Variant | Key |
|---|---|
| Active=Home | `5f1f7833879b6b3c39beb191872d57efa5a8af11` |
| Active=Practice | `368f8576e3c6bf42d7d5146dcee7adc07702b951` |
| Active=Progress | `7f43887ccedcae0d7a290e4e5bcdc533df010681` |
| Active=Library | `9494053a1e753a8db827fd03ef235e505dca85a3` |
| Active=Profile | `f528412a756145074841a73574b44e5f40087abf` |

## Private building blocks (do not insert)

| Component | Variants and keys |
|---|---|
| _Segment item | Selected=True `4ba4509449ea8d32ee164d44bfa3674c7ab96abe` · Selected=False `98872ae6563420e0519e37fab9933380af09344e` |
| _Step segment | State=Done `e7c77c770873e164046410231261c6612bc1342b` · State=Todo `f255b8ba7a7ae222c7a8f3dab7b4a4f751096216` |
| _Tab item (properties: Icon INSTANCE_SWAP `Icon#264:0`, Label TEXT, State) | State=Default `89487da2a270501ef29cce255017ead6a6d5dcf1` · State=Active `8da8e359cfc4cc3bb8b16313f6383cf82bf7433e` |
