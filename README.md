# TouchableOnlyButton

**December 2026 update** · [Google issue #279001772](https://issuetracker.google.com/issues/279001772)

I wanted a tap to open an `AlertDialog` and **Tab → Enter** to leave it closed. Switching to [Compose’s v2 test rule](https://developer.android.com/develop/ui/compose/testing/migrate-v2) made my tap test pass. In the running app, Enter still opened the dialog.

**Use pressed state for visual feedback.** To exclude keyboard activation, handle the keys directly. To recognize a finger gesture, check the pointer type.

## What went wrong

In [the original Compose 1.2.0 sample](https://github.com/dozmaden/TouchableOnlyButton/tree/4b9a0d55f33bdf2d48a71109bb1ae59449155d9e), the [button](app/src/main/java/com/example/testsandbox/MainActivity.kt) collects `isPressed` with `collectIsPressedAsState()`. Its `onClick` handler only opens the dialog if that value is still true.

The [test](app/src/androidTest/java/com/example/testsandbox/ButtonTest.kt) calls `performClick()` and looks for the node tagged `alert`. On Android, that call injects a tap. I saw both press and release events, and `onClick` ran, but the pressed-state check failed.

A press can end before the handler reads the state. Since Compose Foundation 1.3.0, [keyboard activation can also emit press interactions](https://github.com/androidx/androidx/commit/47693473b874dc547c7711c6d3bae25fd051fa80). The Boolean alone cannot tell you what triggered the click.

## How to test the original sample

The sample keeps the original button and uses the v2 test rule by default. The tap and assertion are unchanged. I retested with Compose 1.13.1 on an Android 16 (API 36) emulator, using the same app APK throughout.

| Test rule | Dialog appeared |
| --- | ---: |
| Original rule | 0 of 5 runs |
| v2 rule | 5 of 5 runs |
| Original rule restored | 0 of 2 runs |

### Reproduce the original failure

With one emulator connected, run `./gradlew :app:connectedDebugAndroidTest`. The test should pass. To reproduce the missing dialog, change only the import in `ButtonTest.kt` and run the same command again.

```diff
-import androidx.compose.ui.test.junit4.v2.createComposeRule
+import androidx.compose.ui.test.junit4.createComposeRule
```

Restore the `v2` import to return to the passing test. The v2 rule, available since Compose UI Test [1.11.0](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.11.0), queues coroutine work with `StandardTestDispatcher`. The old rule uses `UnconfinedTestDispatcher`, which can run work immediately. No delay was needed.

### If you still use the old rule

On Compose 1.13.1, explicitly choosing the dispatcher also passed the test. This [option arrived in 2025](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.10.0-alpha02), after I filed the report.

```kotlin
import androidx.compose.ui.test.junit4.createComposeRule
import kotlinx.coroutines.test.StandardTestDispatcher

// Inside ButtonTest
@get:Rule
val composeTestRule = createComposeRule(effectContext = StandardTestDispatcher())
```

With the original rule’s defaults, splitting the tap into separate down and up events, waiting for idle, and simulating a 180 ms press all failed to make the dialog appear.

## How to handle input in the app

Outside the test rule, the original button opened the dialog for **2 of 4 quick taps**, **3 of 3 touches held for 180 ms**, and **2 of 2 Tab → Enter sequences**. These were simulated inputs on the same emulator with Compose 1.13.1.

### To block keyboard activation

Keep standard keyboard support for ordinary buttons. If you specifically need to block activation keys, remove the pressed-state check and consume both key-down and key-up events with [`onPreviewKeyEvent`](https://developer.android.com/reference/kotlin/androidx/compose/ui/input/key/onPreviewKeyEvent.modifier). Tab still moves focus.

```kotlin
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.input.key.key
import androidx.compose.ui.input.key.onPreviewKeyEvent

// Inside TouchableOnlyButton, using the existing showDialog state
Button(
    onClick = { showDialog.value = true },
    modifier = Modifier.testTag("button").onPreviewKeyEvent { event ->
        when (event.key) {
            Key.Enter, Key.NumPadEnter, Key.DirectionCenter, Key.Spacebar -> true
            else -> false
        }
    }
) {
    Text("Click me!")
}
```

Move the existing `if (showDialog.value)` block after the button. On Compose 1.2.0, opt in to `ExperimentalComposeUiApi` for the key constants.

On 1.2.0 and 1.13.1, the original tap test passed and Tab → Enter left the running app’s dialog closed. I tested Enter only. This filter still allows mouse, stylus and accessibility clicks.

### To require a finger gesture

For a gesture that specifically requires touch, use [pointer input](https://developer.android.com/develop/ui/compose/touch-input/pointer-input/tap-and-press) and check for [`PointerType.Touch`](https://developer.android.com/reference/kotlin/androidx/compose/ui/input/pointer/PointerType). Recognize a completed, uncancelled tap before taking action. Provide an accessible alternative for users who cannot perform the gesture. This is a design option I haven’t tested in this sample.

### Test both sides of the requirement

- **Touch** — Inject a tap and assert that `alert` appears.
- **Keyboard** — Start with the dialog closed. Press Tab, verify the button has focus, then press Enter and assert that `alert` stays absent. Without the focus check, the test can pass simply because the key went elsewhere.
- **Accessibility** — If the button should support accessible activation, invoke its semantic click action separately and verify that the dialog opens.

## Original recordings from April 2023

### Tapping the button in the app

https://user-images.githubusercontent.com/55023230/233374804-f07ad19f-6e23-4c95-873b-cf9e1c514828.mp4

### The failing Compose test

https://user-images.githubusercontent.com/55023230/233374830-314dcc93-c1d2-44db-a867-76aeb5cb485e.mp4
