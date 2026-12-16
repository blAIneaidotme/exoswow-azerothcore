# Console Port Configuration

- Conversation ID: `6a69691e-23c4-83e8-b8c2-6fa6d62a4efe`
- Exported: 2026-12-16T02:18:08.678Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

I would like to try to get the addon Console Port working and configured correctly so I can figure out how it works

## User

everything is already installed. we just need to configure it

## Assistant

Understood—no installation work. We’ll configure the existing ConsolePort setup for your WotLK 3.3.5a client, one step at a time.

Launch WoW and open **AddOns** from the character-selection screen. Confirm that **Load out of date AddOns** is checked, then tell me every ConsolePort-related entry shown there and whether each one is enabled. A screenshot is perfect.

## User

[Image attachment]

it is not recognizing my controller

## Assistant

ConsolePort is loaded correctly, but the controller-input layer is missing. The old WoW 3.3.5a client cannot read the controller directly; ConsolePortLK requires **Steam Input** to translate controller buttons into keyboard inputs. [ConsolePortLK’s mapper documentation confirms Steam Input is the supported Linux option.](https://github.com/leoaviana/WoWmapperX)

Don’t skip the L1 button. While WoW is still open:

1. Press the **Steam** button.
2. Open **Controller Settings**.
3. Tell me the name shown under **Current Button Layout**—or send a screenshot of that screen.

We’ll correct that layout first, then restart ConsolePort calibration.

## User

[Image attachment]

it was not set to the dual sense controller

## Assistant

That was the problem. The screenshot now confirms **DualSense Edge Wireless Controller** is selected.

Leave this screen as-is for the moment, return to WoW, and press **L1** at the ConsolePort calibration prompt. It should now register and advance. If it does, continue through calibration; if it still does nothing, stop there and send me the result.

## User

I did select the dual sens controller, but when I close out that window it resets and the calibration still is not possible

## Assistant

You’re right—the DualSense selection is only choosing which controller’s layout page you’re viewing. It resets visually when you close the window, so it did not fix the input path.

The DualSense needs to be placed first in Steam’s controller order:

1. Open **Steam → Controller Settings** while WoW is running.
2. Select **Reorder Controllers**.
3. Move **DualSense Edge Wireless Controller** to position **1** and the Steam Deck controls to position **2**.
4. Return to WoW and test **L1** again.

Also, the generic **Keyboard (WASD) and Mouse** layout may still prevent calibration because L1 is commonly mapped as a mouse input, while ConsolePortLK expects translated keyboard presses. If changing the controller order doesn’t make L1 register, stop there—we’ll replace that generic layout with a ConsolePort-compatible one. [ConsolePortLK’s mapper documentation confirms that Steam Input must supply the translated inputs on Linux.](https://github.com/leoaviana/WoWmapperX#non-windows-systems-and-wowmapperx-alternatives)

## User

[Image attachment]

the options are grayed out

## Assistant

Yes—both controllers are disabled in **Controller Order**, so they cannot be reordered. My previous direction was incorrect; controller order is not the solution here.

Close this window, then:

1. Open the **DualSense Edge** controller-layout page.
2. Select the current **Keyboard (WASD) and Mouse** layout.
3. Open **Community Layouts**.
4. Look for a layout named **ConsolePortLK** or **ConsolePortLK Xbox Elite controller layout**.

Send me a screenshot of the Community Layouts page before applying anything. Steam Input must translate the DualSense buttons into the keyboard bindings ConsolePortLK recognizes. ([Available WotLK Steam Input layouts](https://www.steaminputdb.com/app/world%20of%20warcraft%20wotlk))

## User

that is still not working. I found a template that said ConsolePort DualSense but it DOES NOT REMEMBER MY CONTROLLER PREFERENCE AND IT RESETS TO THE STEAM DECK CONTROLLER WHEN THAT WINDOW CLOSES

## Assistant

You’re right: Steam is not saving the DualSense as a preferred controller. That selector merely chooses which controller’s layout page you’re viewing; it defaults back to the Steam Deck when reopened.

More importantly, **“ConsolePort DualSense” is not the layout documented for ConsolePortLK**. Use this exact community layout:

**`Gamepad leoaviana ConsolePortLK` by `Prrg`**

Open **Community Layouts**, enable **Show All Layouts**, select that exact layout, and press **Apply Layout**. Do not worry when the controller-page heading later displays Steam Deck again.

ConsolePortLK’s official instructions specifically identify that layout as the Steam Input fallback. [ConsolePortLK Steam instructions](https://github.com/leoaviana/ConsolePortLK/blob/master/README.md#3-steam-game-controller-layout)

After applying it, return directly to the L1 calibration prompt and test L1 once.

## User

that doesnt exist, either by search or by going through the template list

## Assistant

You’re correct. I misread the listing: **“Gamepad leoaviana ConsolePortLK” is an Xbox Elite community configuration tied to a specifically named non-Steam shortcut—not a universal DualSense template.** That is why it does not appear for your DualSense Edge. [The listing confirms the controller type is Xbox Elite.](https://www.steaminputdb.com/config/3442120074)

Stop searching for it.

For the next test, select the **DualSense Edge** in Steam’s layout editor and manually change only:

**L1 → Keyboard key `U`**

Apply the change, close the overlay, and press L1 at ConsolePort’s calibration prompt. The editor returning visually to “Steam Deck” is not a controller preference being lost; that selector only determines which controller layout you’re currently viewing.

If L1 registers, we know Steam Input is reaching WoW and can build the remaining DualSense mappings. If it still does nothing, Steam Input itself is not routing the DualSense into this WoW shortcut, and we’ll address that instead.
