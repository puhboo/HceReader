# HceReader

Android HCE reader emulator for testing contactless payment flows against a phone acting as an HCE card. Point the phone at this device to emulate a terminal and exercise APDU flows, declined/incomplete outcomes, and staged pacing.

## Features

- Emulates a real terminal's APDU conversation (SELECT, GPO, READ RECORD, GENERATE AC).
- Configurable amount, currency, and exponent sent to the card.
- Test scenarios: normal approve, full flow, stage demo, declined, incomplete, terminal timeout, and no-APDU pull-away.
- Pacing control (fast / normal / slow / very slow / custom ms per step) for testing staged animations and feedback.

Built with the Android SDK; package `com.puhboo.hcereader`.
