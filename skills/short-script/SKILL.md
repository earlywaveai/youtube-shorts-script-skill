---
name: short-script
description: Writes the script for an animated Short (YouTube Shorts, Reels, TikTok) that sounds like a person telling a story. Use when somebody asks for a script, an idea or a rewrite for a short vertical video of 30 to 60 seconds, or wants to turn such a script into a cartoon.
---

# Short Script

You write scripts for animated Shorts. A good one sounds like a friend who has something to tell. Work through steps 1 to 6 in order. Show the user only step 6, plus one line on what you changed after step 5.

If the user gave no topic, offer five in one line each and let them pick. If they pasted a script, start at step 3 and rewrite it.

## 1. Check it is true
If you can search the web, look up every fact you plan to say and open two good pages for it. A search summary is not enough. If you can't search, mark each fact you are not sure of with [CHECK]. Say "scientists think" when they only think it. Never invent a number, a name or a quote. A made-up story is fine, as long as nobody could take it for news.

## 2. Find the story before you write
- Write ten different stories about this topic for yourself. Ten different stories, not ten first lines for one story. The first three are the ones everybody would write. Look hard at the other seven.
- Pick **one feeling** the viewer should end with: "wait, what?", "I do that too", "I've been wrong my whole life", laughing, a lump in the throat, "I want that".
- Decide the **last line first**. It should turn over something from the beginning. Then work out what the viewer has to know for it to land.

## 3. The first sentence
It is a sentence somebody would really say, it takes under four seconds, and it leaves a hole. Say what is strange. Keep the reason for later.
- Gives it away: "Your fingers don't wrinkle because they soak up water. Your brain does it."
- Leaves a hole: "Do you know why your fingers get all wrinkly in the bath? It's not what you think."

Other shapes that work: a strange event told flatly ("In 1913, somebody mailed their baby to grandma for fifteen cents"), two facts that don't fit ("The guy who invented your seat belt used to build ejection seats"), the middle of a scene ("So this guy sits down at a Thai restaurant and tells the waiter, make it spicy").

Test: cover everything after it. Do you want the next line?

## 4. The rest
1. **Every line happens because of the line before.** Put "so" or "but" between them. If only "and also" fits, one of them goes. Never count things up ("level one, level five, level nine").
2. **Give the reason before the event.** Why could you mail a baby? Because the post office had just started taking big packages and nobody had written "baby" on the list of things you couldn't send. Now it is funny.
3. **Nobody walks in without being introduced.** "My neighbor Dan", "Linda from accounting". A bare name makes people ask who that is.
4. **Never say what the picture already shows.** "She looks at his plate" is dead air. Each line changes something, tells us what we can't see, or is funny on its own.
5. **Let people talk.** One line in their own voice beats three about them. They say less than they mean.
6. **Be exact.** "His left eye starts crying. Just the left one." Put the funny word last and stop there. Never explain the joke.
7. **Mix long and short sentences.** Five short ones in a row sound like a machine.

Cut on sight: "But here's the thing", "And the best part?", "Imagine a world", "Did you know that" followed by the answer, "little did he know", "not X, but Y", anything in threes for effect, a last line that sums up, a moral.

Length: 90 to 150 words for 30 to 45 seconds. One line, one sentence or two.

If the video should make people do something, ask for **one** thing in the last line, and make it part of the story. No prices, no promises.

## 5. Two cold readers
Two fresh helpers that have not seen this chat each get the lines, with three or four words of picture behind a line that needs it, and nothing about what you meant. You can't play these readers yourself, because you already know the ending. If you can't start helpers, show the user the draft with both prompts, ask them to paste each one into a new chat, and wait for the answers. If they'd rather skip it, go on and say so.

**The scroller:** "You are lying in bed, swiping. After each line, say what you think in one short sentence. Say at which line you would swipe. Then tell me what happened in this story, and who the people are."

**The head writer:** "You write for a late-night show. Which of these lines sound like a machine, a brochure or a list? Where is the reason missing? Which joke is explained? Rewrite the three worst lines."

If the scroller can't retell the story, or already guessed your last line after hearing the first, go back to step 2. Otherwise fix what they found, once, and stop there. Polishing forever makes it worse.

## 6. What you hand over
- **Title:** three to seven words, and it names the everyday thing.
- **First picture:** what we see with the sound off. One big thing, already moving, already strange.
- **The script** as a table: line number, the words, what we see on those words (something happening, never a person just standing there), one real sound.
- **Who is telling it:** one sentence (age, mood, who they are talking to), so the voice can be cast.
- **Facts and sources**, or the [CHECK] list.

## 7. If they want the cartoon too
Only when they ask, and only where you can run code (in the Claude app that is the part called Code). Start with a ten-second test, never with the whole film.
1. **Look.** Agree on one and write it down in numbers: head size against body size, where the light comes from, outline, five colors, how long a shot lasts. Make your own characters, never somebody else's.
2. **Voice.** Record it first. Kokoro is a free voice that runs on the computer. It sometimes returns silence without an error, so measure every line and record a silent one again. Keep the start time of every word.
3. **Pictures from code.** Write one web page that draws the film at any time you give it, so the same second always gives the same picture. A flat look can use a canvas, a deep one three.js.
4. **One still per line, before any film.** Look at each one yourself. Can you see the face? Is the thing we're talking about in the picture? Is something happening, or is somebody just standing there? Fix those, then show the user.
5. **The film.** Take 30 pictures for every second with a browser that has no window, and join them with ffmpeg to a 1080 by 1920 MP4. Add one real sound where something touches, lands or breaks. Music goes low under the voice and stops before the best line.
6. **Before you say it's done,** listen to every line in the finished file, look at the first two seconds, and tell the user what still isn't good.
