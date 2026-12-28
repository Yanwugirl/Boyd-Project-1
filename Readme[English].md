# Project 1: Complete Three-Act Quick Start

This package includes Act 1, Act 2, Act 3, and the shared ending screen.

## Launching and Connecting

1. Extract the files to a new folder.
2. Close the command window of the old server to free up port 3000.
3. Double-click START_PROJECT1.cmd. Your computer must have Node.js installed; dependencies will be installed upon first launch.
4. In the “Connection settings” section on the home page, select an installed Ollama model, such as gemma3:1b. You can also use “Prepared” or “Direct” mode first to test the entire process.
5. Click “Create a room.” Open Player 1 on the first device and send the full Player 2 invitation to the other device.

Keep the server command window open during gameplay. The second device only needs a browser. Use the invitation generated this time as the address—it contains the room parameters—and do not send “localhost” to the other device. You’ll need to check on-site whether devices can access each other over the campus network.

## Act 1 Dialogue

Each player sends at least two messages, then confirms “Continue together.” If either player clicks “Continue” first, the other will receive a prompt to continue. Once both players have loaded the next scene, they enter Act 2 together.

## Act 2: The Filter Room

First, both players compare the original lines from Act 1 with the delivered text, then each clicks “Step into the room.”

Next, there are up to three rounds, each using a line that was actually sent in Act 1. There are three cards in the room: the original line, the delivered rewritten version, and the comforting message the interface intends to convey. The person writing the line may only use their light (finger or mouse) to point at the original line: the moment they move, the interface pulls the light toward the comforting message; only by remaining still will the light return to its original position. The person receiving the line must recognize the other’s flickering light—without being misled by the interface’s steady light—and position their own light on the same card. Once both players align, the original line is restored, and they click “Next message” together.

After three rounds, both players’ lights enter the central circle together to form a key. They then each confirm “Continue together” to proceed to Act 3.

Click “Use my hand” to use camera gestures; you can also use a mouse, touchscreen, or arrow keys. For detailed rules and configurable parameters, see docs/ACT2_Design_and_Playtest_Instructions.md.

## Act 3: Free Communication

1. Player 1 clicks “Offer the shared key.”
2. Player 2 clicks “Open the space together.” If more time is needed, click “I need a little more time” and re-invite later.
3. The shell opens, the scene warms up, and free-form chat begins.
4. You can type in Chinese, English, multi-line text, and emojis. Press Enter to send, and Shift + Enter to start a new line. The limit per message is 2,000 characters.
5. Both players can send messages simultaneously. Messages sent here are delivered exactly as typed, without undergoing the rewriting process from Act 1.
6. To end the session, one player clicks “Close together”; the other will see a prominent confirmation prompt. After both confirm, the shared ending screen appears.
7. Click “Read our conversation” to review the chat, then click “Back to the ending” to return to the ending screen.

You decide the chat duration and number of messages. There is no requirement to send a specific phrase at the end. Unsent text remains in the draft section of this window and can be restored after refreshing. If the connection is lost, simply wait for both parties to reconnect to continue.

The room retains the most recent 500 messages from Act 3 and automatically preserves the latest content when resuming the chat. The room and delivery logs will be cleared if the server is shut down or restarted.

## About Gestures

Act II and Act III will automatically enable the camera (ml5 handPose). In Act II, the tip of your index finger serves as your light within the room; hold your finger on a button for 1.5 seconds to press it. If your hand is out of view, the mouse will automatically take over. The camera feed remains only in your own browser; only the coordinates of your index finger tip are transmitted.

**You must enable graphics acceleration in your browser**; otherwise, hand recognition will fail and performance will be very sluggish. Edge: `edge://settings/system` → “Use graphics acceleration when available” → Restart. You can check this first by opening `http://localhost:3000/hand-test.html`: The “Graphics backend” must not be set to “CPU”; when you raise your hand, green and yellow dots will appear.

On another computer, open the invitation link starting with `https://`; the first time, you’ll see a warning that the certificate is not secure—select “Advanced → Continue to this site.” When testing on the same computer, use gestures in one window and the mouse in the other.


Translated with DeepL.com (free version)