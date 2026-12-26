# RefMotion 🎬

**Reference video ရဲ့ style ကို ယူပြီး ကိုယ့်အကြောင်းအရာနဲ့ motion video အသစ် ထုတ်တဲ့ pipeline**

သူများတွေ skill file ရောင်းစားနေချိန်မှာ ဒါကို အခမဲ့ မျှဝေပါတယ်။
AI agent (Antigravity / Muse / ChatGPT) နဲ့ အလုပ်လုပ်တဲ့နည်းပါ — code ရေးတတ်ဖို့ မလိုပါဘူး။

## ဘယ်လိုအလုပ်လုပ်လဲ

```
Ref video → audio/SRT ထုတ် → script ရေး → AI အသံ (Gemini TTS)
→ skill mention + ref ပို့ → motion video ထွက်
```

စမ်းသပ်ပြီး ရလဒ်များ:
- Ref style copy: ၉ မိနစ်
- ကိုယ့် script + အသံနဲ့ video အသစ်: ၈ မိနစ်
- Style အသစ်နဲ့ ပြန်လုပ်: ၆ မိနစ်

## လိုအပ်တာတွေ

1. **AI agent** — Antigravity (အခမဲ့) / Muse / ChatGPT
2. **Motion skills** (အခမဲ့ open-source):
   - [remotion-dev/skills](https://github.com/remotion-dev/skills) — Remotion skill ၁၄ ခု
   - [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) — shot recipe ၁၂၄ ခု
   - [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) — motion design ၉ ခု
3. **Node.js** — Remotion render အတွက် (မရှိရင် headless Chrome နဲ့လည်း ရတယ်)
4. **အသံ** — Google AI Studio မှာ Gemini 3.8 Flash TTS, voice "Leda"
5. **SFX** — Wyzowl CC0 pack (အခမဲ့)

## ⚠️ အရင်ဖတ်ပါ (စမ်းသပ်ပြီး သိရတာ)

- **Zip ကို Gemini/ChatGPT chat ထဲ တိုက်ရိုက် မထည့်ပါနဲ့** — chat က zip ဖွင့်မဖတ်နိုင်ပါဘူး။
  အရင် extract လုပ်ပြီး `SKILL.md` ဖိုင်ကို သီးသန့် upload လုပ်ပါ၊
  ဒါမှမဟုတ် Antigravity skill folder ထဲ ထည့်ပါ။
- **Gemini ရိုးရိုး free account နဲ့လည်း ရပါတယ်** — Android tablet ကနေ လုပ်တာတောင် ရတယ်။
  တခုပဲ **"Task" mode ကနေ သွားရတယ်** (Chat mode မဟုတ်ဘူး) —
  Task mode က file တင်၊ code run၊ MP4 ထုတ်ပေးနိုင်တယ်။
  SKILL.md ကို သီးသန့် upload လုပ်ပြီး ref video + audio + SRT ပါ တွဲပေးပါ။
- Computer ပေါ်က agent (Antigravity / Muse / Codex) နဲ့လည်း ရပါတယ်။

## သုံးနည်း

Agent ကို ဒီ ၄ ခု ပေးပါ:
1. Skill နာမည်တွေ mention လုပ်ပါ (install ထားပြီးရင် zip ပြန်ပို့စရာ မလို)
2. Audio file (အသံက master clock)
3. SRT file (စာသား + timing အတိအကျ)
4. Reference video (style copy ဖို့)

Prompt နမူနာ: [`prompt-template.md`](prompt-template.md) ကြည့်ပါ။
အသေးစိတ် pipeline: [`refmotion/SKILL.md`](refmotion/SKILL.md)

## အရေးကြီးတဲ့ သင်ခန်းစာများ

- **SFX အသံ တိုးလွန်းရင် မကြားရဘူး** — typing သံကို အသံအောက် -17dB လောက် ထားပါ
- **1920×1080 နဲ့ ထုတ်ပါ** — 1024×576 က full screen မှာ ဝါးတယ်
- **မြန်မာစာ** — Noto Sans Myanmar font သုံးပါ၊ tofu စစ်ပါ
- **TikTok outro/watermark** ကို အမြဲ ဖယ်ပါ
- ဂဏန်းတွေ နမူနာဆိုရင် publish မလုပ်ခင် အစစ်နဲ့ လဲပါ

## License

MIT — အခမဲ့ သုံး၊ ပြင်၊ မျှဝေနိုင်ပါတယ်။ Credit ပေးရင် ကျေးဇူးတင်ပါတယ် 🙏

---

# RefMotion (English)

Turn a reference video's style into a new motion-graphics video with your own
script, AI voice, SRT timing and clearly audible SFX — using an AI agent
(Antigravity / Muse / ChatGPT) and free open-source motion skills.
No coding required. See `refmotion/SKILL.md` for the full pipeline and
`prompt-template.md` for a copy-paste prompt. MIT licensed.
