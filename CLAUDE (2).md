# CLAUDE.md - دليل إنتاج الفيديو الآلي عبر Claude Code

هذا الملف هو مرجعك الأساسي (Context & Skills) لتثبيت وتشغيل كافة الأدوات المطلوبة لإنتاج وتعديل الفيديوهات تلقائياً من أي ملف نصي أو صور أو مقاطع خام.

---

## 1. المتطلبات الأساسية للنظام (Core Prerequisites)
قبل البدء في أي مشروع فيديو، تحقق من تثبيت هذه الأدوات الأساسية على الجهاز، وإذا كانت مفقودة قم بتثبيتها أو أرشد المستخدم لتثبيتها:

1. **Node.js (v18 أو أحدث):** لتشغيل مشاريع الموشن جرافيك (Remotion / HyperFrames).
   - الفحص: `node -v`
2. **Python (v3.10 أو أحدث):** لتشغيل أدوات التوليد البرمجي والرسوم المتحركة والصوتيات.
   - الفحص: `python --version` أو `python3 --version`
3. **FFmpeg:** الأداة الأساسية لدمج الصوت والصورة، قص الفيديو، تحويل الصيغ، وإضافة الترجمة.
   - الفحص: `ffmpeg -version`
   - التثبيت (macOS): `brew install ffmpeg`
   - التثبيت (Windows): `winget install Gyan.FFmpeg`
   - التثبيت (Linux): `sudo apt update && sudo apt install -y ffmpeg`

---

## 2. أدوات إنتاج الفيديو حسب نوع المهمة (Video Generation Stack)

### المسار الأول: تحويل المستندات والنصوص إلى فيديو موشن جرافيك (مجاني ومحلي 100%)
استخدم هذا المسار عندما يطلب المستخدم تحويل ملف (PDF, TXT, MD, DOCX) أو بيانات إلى فيديو شرائح متحركة، إنفوجرافيك، أو شرح بصري:

- **الأداة الرئيسية:** **Remotion** (مكتبة React لإنشاء الفيديوهات برمجياً).
- **خطوات التنفيذ التلقائي:**
  1. أنشئ مشروعاً جديداً:
     ```bash
     npx create-video@latest my-video --blank
     cd my-video
     npm install
     ```
  2. اقرأ الملف المرفق من المستخدم، ولخص محتواه إلى مشاهد (Scenes) مدة كل مشهد 4-6 ثوانٍ.
  3. اكتب مكونات React داخل مجلد `src/` مع حركات سلسة (`spring`, `interpolate`) وتصميم احترافي (دقة 1920x1080 لليوتيوب أو 1080x1920 للريلز/تيك توك).
  4. صدّر الفيديو النهائي بصيغة MP4:
     ```bash
     npx remotion render src/index.ts Main out/final_video.mp4
     ```

### المسار الثاني: الفيديوهات التعليمية والرسوم البيانية الرياضية/التقنية
استخدم هذا المسار للشروحات الهندسية، المعادلات، الرسوم البيانية، والأنيميشن التعليمي:

- **الأداة الرئيسية:** **Manim** (مكتبة Python).
- **التثبيت:**
  ```bash
  pip install manim
  ```
- **التشغيل والتصدير:**
  ```bash
  manim -pqh scene.py SceneName
  ```

### المسار الثالث: إضافة التعليق الصوتي والترجمة التلقائية (Voiceover & Subtitles)
لجعل الفيديو احترافياً بصوت بشري طبيعي وترجمة متزامنة دون تكلفة:

1. **توليد الصوت مجاناً (Edge-TTS):**
   - التثبيت: `pip install edge-tts`
   - مثال توليد صوت عربي احترافي:
     ```bash
     edge-tts --voice ar-SA-HamedNeural --text "النص المطلوب قراءته هنا" --write-media voiceover.mp3 --write-subtitles subtitles.vtt
     ```
   - أصوات عربية مقترحة: `ar-SA-HamedNeural` (رجالي)، `ar-SA-ZariyahNeural` (نسائي)، `ar-EG-ShakirNeural` (مصري).

2. **توليد الترجمة من فيديو موجود (OpenAI Whisper المحلي):**
   - التثبيت: `pip install openai-whisper`
   - استخراج ملف الترجمة SRT:
     ```bash
     whisper input_video.mp4 --model medium --language ar --output_format srt
     ```

### المسار الرابع: توليد مشاهد فيديو واقعية بالذكاء الاصطناعي (AI Video APIs / MCP)
إذا طلب المستخدم مشاهد واقعية (Text-to-Video أو Image-to-Video) ولديه مفتاح API:

- **الأدوات المدعومة عبر API / MCP:**
  - **Fal.ai / Replicate API:** لتشغيل نماذج مثل Kling و Runway و Luma Dream Machine و Minimax عبر طلبات `curl` أو Python (`pip install fal-client replicate`).
  - **HeyGen API:** لتوليد فيديو بمتحدث افتراضي (Avatar) يقرأ النص.
- **قاعدة مهمة:** لا تكتب أي مفتاح API داخل الكود مباشرة؛ اطلب من المستخدم وضعه في ملف `.env` واستدعه عبر متغيرات البيئة.

---

## 3. أوامر FFmpeg الجاهزة للمونتاج السريع (Post-Production)

- **دمج الصوت مع الفيديو:**
  ```bash
  ffmpeg -i video.mp4 -i voiceover.mp3 -c:v copy -c:a aac -shortest output.mp4
  ```
- **حرق الترجمة (SRT) داخل الفيديو بخط واضح:**
  ```bash
  ffmpeg -i input.mp4 -vf "subtitles=subtitles.srt:force_style='FontSize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=3'" output_subtitled.mp4
  ```
- **تغيير أبعاد الفيديو إلى طولي (9:16 للريلز والشورتس):**
  ```bash
  ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2" reels_output.mp4
  ```

---

## 4. بروتوكول العمل عندما يعطيك المستخدم ملفاً (Workflow Rules)
عندما يضع المستخدم ملفاً في المجلد ويطلب تحويله إلى فيديو، التزم بالتالي:
1. **افحص البيئة أولاً:** تأكد من وجود `node` و `ffmpeg` و `python` قبل كتابة أي كود.
2. **اقرأ وحلل الملف بالكامل:** استخرج الفكرة الرئيسية، العناوين الفرعية، والنقاط القابلة للعرض البصري.
3. **اكتب السيناريو (Script & Storyboard):** قسّم المحتوى إلى مشاهد واضحة (نص قصير على الشاشة + نص للتعليق الصوتي + وصف الحركة).
4. **ولّد الصوت أولاً:** استخدم `edge-tts` لحساب المدة الزمنية الدقيقة لكل مشهد حتى يتطابق الصوت مع الصورة تماماً.
5. **ابنِ المشاهد وصدّر الفيديو:** استخدم Remotion (أو Manim/FFmpeg حسب الطلب) وأخرج ملف `final_video.mp4` في المجلد الرئيسي.
6. **تحقق من النتيجة:** تأكد عبر `ffprobe` أن ملف الفيديو الناتج يعمل بنجاح ويحتوي على مسار صوتي ومسار فيديو سليمين.
