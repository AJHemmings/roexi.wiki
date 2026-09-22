# How to Install

roexi is two separate pieces that both need to be in place:

| Piece | What it is | Where it goes |
|---|---|---|
| **The app** | The desktop program you actually look at | Anywhere you want — its location doesn't matter |
| **The addon** | A small Windower add-on that talks to the game client | **Must** go inside your own Windower installation's `addons` folder |

The addon's location is the part that trips people up, because Windower isn't always installed in the same place for everyone — it depends on where *you* put it when you set it up. This guide walks through finding your own folder rather than assuming one.

## 1. Download the release

Go to the [**Releases**](https://github.com/AJHemmings/roexi/releases/latest) page and download two files from the latest release:

- **`roexi_<version>_x64-setup.exe`** — the app installer.
- **`roexi-addon-v<version>.zip`** — the addon.

## 2. Install the app

Run the installer. When it asks where to install, the default is fine — or pick anywhere else you like. This choice has no effect on whether roexi works; the app just needs to be run, from wherever it ends up.

## 3. Find your Windower `addons` folder

This is **not** the same thing as your FFXI game install folder. It's wherever *Windower itself* lives — which could be:

- `C:\Program Files (x86)\Windower4\`
- A folder you chose yourself when you extracted Windower (e.g. `D:\Windower4\`, `E:\ffxi\`, or anywhere else)

If you're not sure where yours is, the quickest way to check:

1. Right-click the shortcut/icon you normally use to launch Windower.
2. Choose **Properties**.
3. Look at the **Target** or **Start in** field — that path is your Windower folder.

Once you've found it, look inside for a folder literally named **`addons`**. That's the one you need.

## 4. Install the addon

1. Extract `roexi-addon-v<version>.zip`.
2. You should get two files: `roexi.lua` and `dkjson.lua`.
3. Create a new folder named exactly `roexi` inside your Windower `addons` folder from step 3.
4. Put both files directly inside that new `roexi` folder.

When you're done, the path should look like:

```
<your Windower folder>\addons\roexi\roexi.lua
<your Windower folder>\addons\roexi\dkjson.lua
```

Not `addons\roexi.lua` directly, and not `addons\roexi\roexi\roexi.lua` — the `.lua` files sit one level inside a folder called `roexi`.

## 5. Load the addon in-game

Log into FFXI through Windower as usual, then type:

```
//lua load roexi
```

You should see a small `[roexi]` message in your chat log confirming it loaded.

## 6. Launch the app

Open roexi (wherever you installed it in step 2). If the addon loaded correctly, your character should show up connected within a few seconds — no further setup needed.

Repeat step 5 (`//lua load roexi`) for every character/client you want roexi to see, up to 6.

## Troubleshooting

- **App doesn't show any characters**: double-check the addon actually loaded (`//lua load roexi` should not show an error), and that the folder structure in step 4 is exactly right — a common mistake is extracting the zip so the `.lua` files end up nested one folder too deep.
- **"Listener not bound" in Settings**: something else on your PC is already using port `24244`. Close whatever that is and restart roexi.
- **Still stuck**: open an [issue](https://github.com/AJHemmings/roexi/issues) with what step you're on and what you're seeing.
