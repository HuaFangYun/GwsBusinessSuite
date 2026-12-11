# World News: English everywhere (10-12-26)

Grant: "I no longer want to see English translation pending ... instead of the English info." Approved:
LibreTranslate beside the app, and all three steps.

## Found (production, 10-12-26)
- 24 h: 8,441 non-English stories, 175 with an English headline; 331 headlines translated against
  ~27,000 foreign reports; 769,000 reports queued.
- LibreTranslate had run on the AI droplet since 05-12-26 but was almost never used: the headline
  batch was the queue's top 100 regardless of language, and the top was always languages it lacked
  (Russian, Ukrainian, Polish...), so it returned nothing and every batch fell to the language model.
- It also sat at its 1.4 GB cap with 9 languages (604 GB of disk reads: swapping models), 1.5 s a
  headline. The queue query took 12.6 s.

## Done (10-12-26, Claude)
1. No placeholder: `WorldArticle.DisplayTitle` falls back to the report's own headline with
   `NeedsEnglish`; report rows show a language badge; `EventOverview.ShownTitle` replaces
   `Headline ?? Title` in 26 places, so the internal marker never shows; documents name an
   untranslated report "<Language> report".
2. What you open first: `WorldNewsService.TranslateStoryNowAsync` translates a story's reports when
   it's opened (World News list detail and the story page), ahead of the queue.
3. LibreTranslate in docker-compose.yml on the web droplet (17 languages, 3 GB, 3 cores, no published
   port, `WorldNews__TranslatorUrl`). `IMachineTranslator.LanguagesAsync`; the queue asks the machine
   only for its languages and gives the model the rest (`HeadlinesDueEnglish(languages, except)`);
   ids it returns nothing for wait 6 h.

## After deploy (Claude can check with SSH read access)
- [ ] `docker stats gwssuite-libretranslate-1`: memory under the cap, not pinned at it.
- [ ] The production database: English headlines for non-English stories over the last 24 h rising
      from 2% (query in this plan's history: events with summaries or english_article_id).
- [ ] Then stop the AI droplet's old container (`docker rm -f libretranslate` there), giving its
      1.4 GB back to Ollama.
- [ ] If the memory is pinned at the cap, trim LIBRETRANSLATE_LANGUAGES in .env.
