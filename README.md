# thangle-qmk-firmware
This repo is for the firmware portion of the thangle keyboard. The firmware is in QMK.

If wanted, feel free to download the files into your QMK workspace and edit the keymap to your liking!

Or, just simply download the UF2 file and flash it to your keyboard.

   /*
     * ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
     * │ Q │ W │ E │ R │ T │ Y │ U │ I │ O │ P │
     * ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
     * │ A │ S │ D │ F │ G │ H │ J │ K │ L │ ; │
     * ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
     * │ Z │ X │ C │ V │ B │ N │ M │ , │ . │ / │
     * ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
     * │ Shft │ Ctl │ Alt │ RAISE │ _ │ Ent │ left │ down │ up │ right │
     * └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
     */
    [_QWERTY] = LAYOUT_ortho_4x10(
        KC_Q,    KC_W,    KC_E,    KC_R,    KC_T,    KC_Y,    KC_U,    KC_I,    KC_O,    KC_P,
        KC_A,    KC_S,    KC_D,    KC_F,    KC_G,    KC_H,    KC_J,    KC_K,    KC_L,    KC_SCLN,
        KC_Z,    KC_X,    KC_C,    KC_V,    KC_B,    KC_N,    KC_M,    KC_COMM, KC_DOT,  KC_SLSH,
        KC_LSFT, KC_LCTL, KC_LALT, RAISE, KC_SPC,  KC_ENT,  KC_LEFT, KC_DOWN, KC_UP,   KC_RIGHT
    ),

    [_RAISE] = LAYOUT_ortho_4x10(
            KC_1,    KC_2,    KC_3,    KC_4,    KC_5,    KC_6,    KC_7,    KC_8,    KC_9,    KC_0,
            KC_TILD, KC_EXLM, KC_AT,   KC_HASH, KC_DLR,  KC_PERC, KC_CIRC, KC_AMPR, KC_ASTR, KC_BSPC,
            KC_DEL,  KC_LPRN, KC_RPRN, KC_MINS, KC_EQL,  KC_LBRC, KC_RBRC, KC_BSLS, KC_HOME, KC_END,
            KC_ESC,  KC_PGUP, KC_PGDN, _______, KC_TAB,  _______,   _______, _______, _______, _______
    ),
