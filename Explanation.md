# A walkthrough/explanation of the steps that are taken

| State:  | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
|---------|-----|-----|-----|-----|-----|-----|-----|
| user1   | ✅  | 💾  | ❌  | ✅  | ❌  | ❌  | ✅  |
| user2   | ✅  | 💾  | ❌  | ✅  | ❌  | ❌  | ✅  |
| user3   | ❌  | ⚪  | ❌  | ✅  | ❌  | ❌  | ✅  |
| user4   | ✅  | 💾  | ❌  | ✅  | ❌  | ❌  | ✅  |
| user5   | ❌  | ⚪  | ❌  | ✅  | ❌  | ❌  | ✅  |
| user299 | ❌  | ⚪  | ❌  | ❌  | ✅  | ❌  | ❌  |
| user300 | ✅  | 💾  | ❌  | ❌  | ✅  | ❌  | ❌  |

Legend:
    ✅ = Open
    💾 = Saved
    ❌ = Closed
    ⚪ = Nothing

Reading from left column to right. In each state or frame above (the numbered columns), a state is represented. Each successive frame is the change/action that is taken on each user that can be found in your Discord DM list. Between the batches of opening and closing messages, you would want to run discord chat exporter (ideally I get around to automate running that tool, too).

1. It starts out with a number of user PMs open or closed.
2. Save the current state of opened chats in case the user wants to revert.
3. Close the currently opened messages.
4. Open the first batch of chats (this is actually based on the order of the dates when you first messaged someone).
5. Close the first batch then open the next batch (this is actually 2 steps but I already created the table with these steps combined).
 - repeat steps 4 and 5 until all batches have been iterated.
6. Close all open messages.
7. Reopen the messages if the user chose this option before starting the process. Alternatively, you choose against reopening and open the messages you want to see, yourself.