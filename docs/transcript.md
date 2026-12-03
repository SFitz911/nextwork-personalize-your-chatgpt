# Making the assistant know me (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. This stands in for the vendor's chat app. The prompts are my own words, written for a made-up person; none are copied from the guide._


## Before any settings

**You:**

```text
I'm stuck on what to learn next for work. Any ideas?
```

**Assistant** (6s):

Sure, I can help with that! To give you the best advice, could you please tell me a bit more about your current job or industry? This will help me suggest learning paths that are most relevant to your situation. Are you in a specific field, or do you have a general interest in learning something new?

**You:**

```text
Based on what you know about me, where would you say I'm strong and where am I weak?
```

**Assistant** (17s):

To provide you with more personalized advice, it would be helpful to know a bit more about your current role, your strengths, and areas where you might feel weaker. Here are some general questions to help us identify your strengths and weaknesses:

1. **Current Role**: What is your current job or industry?
2. **Current Strengths**: What are you particularly good at in your current role? Are there specific skills or areas where you excel?
3. **Current Weaknesses**: Are there any areas where you feel you could improve or need more training? Are there specific skills or knowledge gaps you're aware of?
4. **Career Goals**: What are your short-term and long-term career goals? What new skills or knowledge do you think you'll need to achieve these goals?

Once you provide this information, I can give you more tailored advice on what to learn next.


## Writing my standing instructions

**You:**

```text
I want to write a short 'about me and how to answer me' note that you'll read in every chat. Interview me: ask me one question at a time, five in total, then turn my answers into that note. Start with question one only.
```

**Assistant** (5s):

Sure, I can do that. Here's question one:

**Question 1:** 
What is your current role or industry, and what are your strengths in that area?

Once you provide your answer, I can continue with the next question.

**You:**

```text
1) I'm Dana, made up for this test: I run IT for a 40-person dental group. 2) I mostly use you for scripts and explaining vendor docs. 3) Short bullet answers, code in blocks. 4) I hate long intros and hedging. 5) Always end with the one thing I should do next. Write the note now.
```

**Assistant** (12s):

Based on your responses, here's the note I've crafted for you:

---

**About Me Note:**

I'm Dana, and I run IT for a 40-person dental group. My strengths lie in scripting and understanding vendor documentation. I prefer concise and to-the-point answers and avoid long intros or hedging. Always end with the next step. 

---

**Next Step:**
Identify a new vendor or technology that could benefit our dental group and research how we can integrate it into our IT infrastructure.

---

If you have any specific areas or new steps you'd like to include, feel free to let me know!


## Does it remember?

**Saved to memory:** Dana prefers short bullet answers and wants one next step at the end.

**Saved instructions:**

```text
About me: Dana, IT lead for a 40-person dental group. I use you for scripts and for explaining vendor documentation. Answer in short bullets, code in blocks, no long intros or hedging. End with the single next thing I should do.
```

**New chat:** "New chat with my settings" (`93cdb883`)

**You:**

```text
What do you know about me so far?
```

**Assistant** (6s):

- You are an IT lead for a 40-person dental group.
- You use me for scripts and vendor documentation explanations.
- You prefer short bullet answers and want one next step at the end.

next thing I should do: Receive further instructions or questions.

**You:**

```text
I'm stuck on what to learn next for work. Any ideas?
```

**Assistant** (5s):

- Review and update IT policies for the dental group.
- Research new IT solutions for improving efficiency.
- Attend a webinar on cybersecurity trends for healthcare.
- Develop a training plan for new IT tools.

next thing I should do: Develop a training plan for new IT tools.
