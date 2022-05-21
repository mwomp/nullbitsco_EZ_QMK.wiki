Here's a bit of a write-up I had for the step-by-step new user guide to creating keymaps. It's been shared a few times around the Nullbits Discord, but I figured I'd make a page for it to exist. If anyone's got any questions or would like some clarification, don't hesitate to ask.


***

1. We'll need a few tools to get started, QMK MSYS and QMK Toolbox. Notepad++ is also a pretty good tool and comes in handy.

Download QMK MSYS: <https://github.com/qmk/qmk_distro_msys/releases/latest>

Download QMK Toolbox: <https://github.com/qmk/qmk_toolbox/releases>

Download Notepad++: <https://notepad-plus-plus.org/downloads/>

***

2) Run QMK MSYS

***

3) Type `qmk setup` and hit `Enter`. If there are any prompts, type `y` and hit `Enter`.

***

4) Compiling a standard keymap.c to edit

There are a few different keymaps that you can choose to compile. If you'd like to use one of the base maps that have some extra functionality, use em! Things like Bongocat for the OLED screen or a VIA-compatible firmware should be used as a starting-point.

	For Bongocat:		Type `qmk compile -kb nullbitsco/nibble -km oled_bongocat`
	Navigate to `C:\Users\[your name]\qmk_firmware\keyboards\nullbitsco\nibble\keymaps\oled_bongocat`


	For VIA:		Type `qmk compile -kb nullbitsco/nibble -km via`
	Navigate to `C:\Users\[your name]\qmk_firmware\keyboards\nullbitsco\nibble\keymaps\via`


	For personal/custom:	Type `qmk new-keymap -kb nullbitsco/nibble` and follow the prompt.
				Then, type `qmk compile -kb nullbitsco/nibble -km [yourKeymapName]`
	Navigate to `C:\Users\[yourName]\qmk_firmware\keyboards\nullbitsco\nibble\keymaps\[yourKeymapName]`

***

5) Make a copy of "keymap.c" somewhere just in case. Open the one within the folder with your proffered code editor, else use notepad.

***

6) Editing the keymap file.

The keymap file is broken up into sections. If there are any key changes you'd like to make, replace them on the keymap. The keycodes cheat-sheet is here: <https://github.com/qmk/qmk_firmware/blob/master/docs/keycodes.md>

The first block of keycodes is the default layer.
The second block of keycodes is your FN (function) layer.
The third one is turned off by default, but still in the keymap.c: it is okay to leave!

In example: If I use the code `MO(Layer2)` on a key, it'll activate Layer2 when pressed. You must put the name of your layer in the "layer_names" and follow example formatting, as well as in the title for the layout.

This is also the section where if you chose a non-standard layout, you'll have to define the layout. I believe there's three layouts for the Nibble: `ansi`, `iso`, and `all`. I have my board setup with `all` for the split left-shift, so in my layer definition, I put `[_MAIN] = LAYOUT_all` [and the rest of the keymap]. Most people will probably use `LAYOUT_ansi`.

***

7) Encoder programming.

The keymap where the encoder is on the layout is for the encoder's button-click. By default it's set to F13. Many people prefer to put `KC_MPLY` there instead, which is `Play/Pause Media`.

Some encoder code might look like this:

    bool encoder_update_user(uint8_t index, bool clockwise) {
      if (layer_state_is(_MAIN)) {
        if (clockwise) {
			tap_code(KC_VOLU);
		} else {
			tap_code(KC_VOLD);
		}
	} else if (layer_state_is(_FN)) {
		if (clockwise) {
			tap_code(KC_MNXT);
		} else {
			tap_code(KC_MPRV);
		}
	} else if (layer_state_is(_MA)) {
		if (clockwise) {
			tap_code(KC_RBRC);
		} else {
			tap_code(KC_LBRC);
		}
	}
    return true;
    }


The `(layer_state_is(_FN))` refers to the layer, specifically the layer named "_FN." This will be whatever you want to name your layer. If the _FN layer is active, then the knob will play the next media track or the previous. Another nice keymap option for encoders are the brackets. Programs like Photoshop use that shortcut for brush size. I have this set to my third layer.

If you end up using different layer-states for your encoder, you'll have to replace the default code with whatever's above.

You can use this code to use the encoder to swap between layers. It might be useful to have this in certain situations: 

    if (clockwise&& selected_layer  < 10) {
            selected_layer ++;
        } else if (!clockwise && selected_layer  > 0){
            selected_layer --;
        }
        layer_clear();
        layer_on(selected_layer);
        break;



    // RGB config, for changing RGB settings on non-VIA firmwares
    void change_RGB(bool clockwise) {
        bool shift = get_mods() & MOD_MASK_SHIFT;
        bool alt = get_mods() & MOD_MASK_ALT;
        bool ctrl = get_mods() & MOD_MASK_CTRL;

    if (clockwise) {
        if (alt) {
            rgblight_increase_hue();
        } else if (ctrl) {
            rgblight_increase_val();
        } else if (shift) {
            rgblight_increase_sat();
        } else {
            rgblight_step();
        }

      } else {
          if (alt) {
                rgblight_decrease_hue();
            } else if (ctrl) {
                rgblight_decrease_val();
            } else if (shift) {
                rgblight_decrease_sat();
            } else {
                rgblight_step_reverse();
            }
        }
    }

***

8) If you want the Big LED, include `#include "big_led.h"` at the top of your code.

***

9) Big LED programming.

I'm not terribly versed in the ways of OLED and Big LED- so I'm not 100% sure what colors will or won't work. I know sometimes the Blue Channel needs to be clipped with OLED, and I know sometimes the Blue Channel is very dim with OLED. You may have to play around and see what specific colors work with OLED. (This will be updated at some point with more concrete answers.)

When programming the Big LED, usually there's a statement like: 

    set_big_LED_rgb(LED_OFF, LED_ON, LED_OFF);

The `LED_OFF` in the first position corresponds to the Red channel of the LED, `LED_ON` in the second to the Green channel, and the `LED_OFF` in the third position to Blue (RGB). Using different combinations of these will result in different colors- if all three are `LED_ON`, it will result in White. Red & Green ON = Yellow, Green & Blue = Cyan, Red & Blue = Magenta. All off is... off.


I have my Big LED set to show Caps Lock as white, and then be on the rest of the time and respond to my current layer. This is the code I've used. If you'd like to use it, you'll have to adjust the layer names to your specific layers, and colors to your choosing:


    void set_big_LED_by_layer(enum layer_names custom_layer) {
      switch (custom_layer) {
        case _MAIN:
          set_big_LED_rgb(LED_OFF, LED_ON, LED_OFF);
          break;
        case _FN:
          set_big_LED_rgb(LED_ON, LED_ON, LED_OFF);
          break;
        case _MA:
          set_big_LED_rgb(LED_OFF, LED_OFF, LED_ON);
          break;
        default:
          break;
	    }
    }

    bool led_update_user(led_t led_state) {    
      if (led_state.caps_lock) {
        set_big_LED_rgb(LED_ON, LED_ON, LED_ON);
	    } else {
        set_big_LED_by_layer(get_highest_layer(layer_state));
	    }  
      return true;
    }

    layer_state_t layer_state_set_user(layer_state_t state) {
      switch (get_highest_layer(state)) {
        case _MAIN:
          set_big_LED_rgb(LED_OFF, LED_ON, LED_OFF);
          break;
        case _FN:
          set_big_LED_rgb(LED_ON, LED_ON, LED_OFF);
          break;
        case _MA:
          set_big_LED_rgb(LED_OFF, LED_OFF, LED_ON);
          break;
        default:
          break;
	    }
      return state;


This allows the Caps Lock color to overwrite the layer-state selection, while allowing it to revert back to the layer-state when turned off. If you'd like to change the colors per layer, you'll have to do so in both layer fields, top and bottom.


If you'd like to just have caps lock, use

    bool led_update_user(led_t led_state) {    
      if (led_state.caps_lock) {
        set_big_LED_rgb(LED_ON, LED_ON, LED_ON);
	    } else {
        set_big_LED_rgb(LED_OFF, LED_OFF, LED_OFF);
	    }  
      return true;
    }

***

10) Re-Compiling to Hex

After you're done setting up your keymap.c with whatever buttons and functions you'd like it to perform, you'll have to write it to a .hex file. Save your file! Then, we'll type `qmk compile -kb nullbitsco/nibble -km oled_bongocat` or `qmk compile -kb nullbitsco/nibble -km [yourKeymapName]` or whatever keymap you chose. It'll spit out the .hex file into this directory (if all goes well) `C:\Users\[yourName]\qmk_firmware\.build`

And we'll want to copy that text! Start up Toolbox, click "Open Local File" or however it's worded and paste your directory into the field, and grab the .hex file. Or navigate to it, I'm not your dad.

***

11) Follow the Flashing Guide with your new .hex! Giv'er a go, take 'er for a spin. Enjoy!




