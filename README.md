# Iatric AI

A real-time AI medical visit companion that transcribes doctor-patient conversations, extracts medical claims from the dialogue, and verifies them against peer-reviewed research papers to help prevent misdiagnosis and medical malpractice. Built to empower patients with clarity and verification in moments that deeply impact their health.

## How It's Made:

**Tech used:** Python, FastAPI, WebSockets, TypeScript, Tailwind CSS, Groq-Whisper, spaCy, Google Gemini AI, PubMed API, Presidio

This project tackles one of healthcare's biggest problems: nearly 800,000 people suffer serious harm from diagnostic errors each year. We built the backend infrastructure to handle real-time medical conversation analysis, which turned out to be way more complex than we initially thought.

The core challenge was processing live audio streams while maintaining HIPAA-level privacy. We implemented WebSockets to handle continuous audio streaming from the patient's device during medical appointments. The audio gets fed into Groq-Whisper for low-latency speech-to-text transcription—this was crucial because patients need to see results in real-time, not minutes later.

Once we have the transcript, the real magic happens. We built a custom NLP pipeline using spaCy that extracts medical claims from natural conversation. This wasn't just looking for keywords—we used dependency parsing to identify link phrasing (like "X causes Y" or "You have Z"), trained NER models to recognize medical entities (diagnoses, medications, procedures), and pattern matching to catch diagnostic statements even when doctors phrase things casually.

For claim verification, we integrated Groq LLaMA-3 to first identify the medical specialty from the conversation context, then queried PubMed via PyMed to pull relevant research papers. Google Gemini AI and the Anthropic SDK analyze these claims against current medical literature and flag each one as Verified, Unverified, or Vague. This gives patients concrete information about what their doctor just told them.

The privacy piece was non-negotiable. Before any data touches an LLM API, it runs through Presidio Analyzer and Anonymizer to strip all personally identifiable information. Names, dates, locations—everything gets sanitized while preserving the medical context we need for verification.

On the frontend side, we worked with TypeScript and Tailwind CSS to build an interface that displays transcription and verification results in real-time, along with full transcript history, appointment summaries, and multi-language translation for accessibility.

## Optimizations

The original NLP pipeline was running medical claim extraction on the entire transcript after each sentence, which caused noticeable lag. We refactored it to use a sliding window approach that only analyzes new sentences plus a small context buffer. This reduced processing time by about 60% and made the real-time experience actually feel real-time.

We also implemented caching for PubMed queries since doctors often discuss similar conditions across appointments. If we've already verified "high blood pressure increases stroke risk" in the last 24 hours, we don't need to re-query PubMed—just pull from cache. This cut our API calls by roughly 40% and sped up verification significantly.

Initially, we were sending raw audio over WebSockets, which was eating bandwidth. Switched to compressed audio format and implemented chunking, which reduced data transfer by about 70% while maintaining transcription quality. These kinds of optimizations are huge when you're dealing with continuous real-time streaming.

## Lessons Learned:

The biggest lesson? **Plan your full-stack integration BEFORE you build anything.** We developed the frontend and backend completely independently, and both worked great in isolation. But when it came time to connect them, we hit a wall. The WebSocket protocols didn't match, the data structures were incompatible, and we ended up having to demo the backend and frontend separately.

If we could do it again, I'd start with a minimal end-to-end prototype—even if it's ugly and barely functional—just to establish the communication layer. Then build out from there. It would have saved probably 20+ hours of integration headaches and resulted in an actually working full-stack app.

On the technical side, we learned a ton about medical NLP. Medical language is incredibly nuanced—doctors say things like "I'm thinking maybe possibly it could be X" which is very different from "You have X." Teaching a model to understand that uncertainty and extract it as "Vague" rather than "Verified" required way more prompt engineering than we expected.

Working with HIPAA-adjacent data also made me way more paranoid (in a good way) about privacy. Every single data flow had to be analyzed for potential leaks. Can't just throw patient data at an API and hope for the best. This project made me a much more security-conscious developer.
