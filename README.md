Last updated: 2026-12-06

# مكتبة pyspelling للغة APL

مكتبة pyspelling للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pyspelling`.

## التثبيت

```
عمار مكتبة تحميل pyspelling
```

أو من داخل مشروعك:

```apl
استورد pyspelling
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pyspelling`، فلازم تكون متسطبة:

```
pip install pyspelling
```

## الكلمات اللي بتضيفها

**243 عنصراً عربياً** (الدوال: 214، الثوابت: 29).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيسبيلينج_اسبيل` | `pyspelling.Aspell` | دالة |
| `بيسبيلينج_اسبيل_جلب_خيارات` | `pyspelling.Aspell.get_options` | دالة |
| `بيسبيلينج_اسبيل_سبيل_تشيك_نو_بيبيلين` | `pyspelling.Aspell.spell_check_no_pipeline` | دالة |
| `بيسبيلينج_اسبيل_سيتوب_ديكتيوناري` | `pyspelling.Aspell.setup_dictionary` | دالة |
| `بيسبيلينج_اسبيل_سيتوب_كوماند` | `pyspelling.Aspell.setup_command` | دالة |
| `بيسبيلينج_اسبيل_كومبيل_ديكتيوناري` | `pyspelling.Aspell.compile_dictionary` | دالة |
| `بيسبيلينج_بلوجين_بلوجين` | `pyspelling.plugin.Plugin` | دالة |
| `بيسبيلينج_بلوجين_بلوجين_جلب_افتراضي_إعداد` | `pyspelling.plugin.Plugin.get_default_config` | دالة |
| `بيسبيلينج_بلوجين_بلوجين_ريسيت` | `pyspelling.plugin.Plugin.reset` | دالة |
| `بيسبيلينج_بلوجين_بلوجين_سيتوب` | `pyspelling.plugin.Plugin.setup` | دالة |
| `بيسبيلينج_بلوجين_بلوجين_فاليدات_خيارات` | `pyspelling.plugin.Plugin.validate_options` | دالة |
| `بيسبيلينج_بلوجين_بلوجين_وفيريد_إعداد` | `pyspelling.plugin.Plugin.override_config` | دالة |
| `بيسبيلينج_تكرار_تاسكس` | `pyspelling.iter_tasks` | دالة |
| `بيسبيلينج_ريسولتس` | `pyspelling.Results` | دالة |
| `بيسبيلينج_سبيل_تشيكير` | `pyspelling.SpellChecker` | دالة |
| `بيسبيلينج_سبيل_تشيكير_جلب_خطأ` | `pyspelling.SpellChecker.get_error` | دالة |
| `بيسبيلينج_سبيل_تشيكير_جلب_خيارات` | `pyspelling.SpellChecker.get_options` | دالة |
| `بيسبيلينج_سبيل_تشيكير_جلب_ساورك` | `pyspelling.SpellChecker.get_source` | دالة |
| `بيسبيلينج_سبيل_تشيكير_سبيل_تشيك_نو_بيبيلين` | `pyspelling.SpellChecker.spell_check_no_pipeline` | دالة |
| `بيسبيلينج_سبيل_تشيكير_سجل` | `pyspelling.SpellChecker.log` | دالة |
| `بيسبيلينج_سبيل_تشيكير_سيتوب_ديكتيوناري` | `pyspelling.SpellChecker.setup_dictionary` | دالة |
| `بيسبيلينج_سبيل_تشيكير_سيتوب_كوماند` | `pyspelling.SpellChecker.setup_command` | دالة |
| `بيسبيلينج_سبيل_تشيكير_كومبيل_ديكتيوناري` | `pyspelling.SpellChecker.compile_dictionary` | دالة |
| `بيسبيلينج_سبيلتشيك` | `pyspelling.spellcheck` | دالة |
| `بيسبيلينج_سبيلينج_تاسك` | `pyspelling.SpellingTask` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_بروسيس_ملف` | `pyspelling.SpellingTask.process_file` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_جلب_تشيكير` | `pyspelling.SpellingTask.get_checker` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_سجل` | `pyspelling.SpellingTask.log` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_شغّل_تاسك` | `pyspelling.SpellingTask.run_task` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_مولتي_تشيك` | `pyspelling.SpellingTask.multi_check` | دالة |
| `بيسبيلينج_سبيلينج_تاسك_والك_سرك` | `pyspelling.SpellingTask.walk_src` | دالة |
| `بيسبيلينج_سجل` | `pyspelling.log` | دالة |
| `بيسبيلينج_فلو_كونترول_فلو_كونترول` | `pyspelling.flow_control.FlowControl` | دالة |
| `بيسبيلينج_فلو_كونترول_فلو_كونترول_ادجوست_فلو` | `pyspelling.flow_control.FlowControl.adjust_flow` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_جلب_بلوجين` | `pyspelling.flow_control.wildcard.get_plugin` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول` | `pyspelling.flow_control.wildcard.WildcardFlowControl` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول_ادجوست_فلو` | `pyspelling.flow_control.wildcard.WildcardFlowControl.adjust_flow` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول_جلب_افتراضي_إعداد` | `pyspelling.flow_control.wildcard.WildcardFlowControl.get_default_config` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول_سيتوب` | `pyspelling.flow_control.wildcard.WildcardFlowControl.setup` | دالة |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول_طابق` | `pyspelling.flow_control.wildcard.WildcardFlowControl.match` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي` | `pyspelling.filters.python.PythonFilter` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_بروسيس_سترينجس` | `pyspelling.filters.python.PythonFilter.process_strings` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.python.PythonFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_جلب_نص_نوع` | `pyspelling.filters.python.PythonFilter.get_string_type` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_ريبلاك_بايتات` | `pyspelling.filters.python.PythonFilter.replace_bytes` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_ريبلاك_ونيكود` | `pyspelling.filters.python.PythonFilter.replace_unicode` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_سفيلتير` | `pyspelling.filters.python.PythonFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_سيتوب` | `pyspelling.filters.python.PythonFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_صفّي` | `pyspelling.filters.python.PythonFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_طابق_نص` | `pyspelling.filters.python.PythonFilter.match_string` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_فاليدات_خيارات` | `pyspelling.filters.python.PythonFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_كاتش_سام_ليفيل` | `pyspelling.filters.python.PythonFilter.catch_same_level` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_هيدير_تشيك` | `pyspelling.filters.python.PythonFilter.header_check` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_يفال_نص_نوع` | `pyspelling.filters.python.PythonFilter.eval_string_type` | دالة |
| `بيسبيلينج_فيلتيرس_بيثون_جلب_بلوجين` | `pyspelling.filters.python.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي` | `pyspelling.filters.javascript.JavaScriptFilter` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_جد_كونتينت` | `pyspelling.filters.javascript.JavaScriptFilter.find_content` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.javascript.JavaScriptFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_ريبلاك_سوروجاتيس` | `pyspelling.filters.javascript.JavaScriptFilter.replace_surrogates` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_ريبلاك_يسكابيس` | `pyspelling.filters.javascript.JavaScriptFilter.replace_escapes` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_سفيلتير` | `pyspelling.filters.javascript.JavaScriptFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_سيتوب` | `pyspelling.filters.javascript.JavaScriptFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_صفّي` | `pyspelling.filters.javascript.JavaScriptFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_مدّد_سرك` | `pyspelling.filters.javascript.JavaScriptFilter.extend_src` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_مدّد_سرك_نص` | `pyspelling.filters.javascript.JavaScriptFilter.extend_src_text` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_يفالوات_بلوك` | `pyspelling.filters.javascript.JavaScriptFilter.evaluate_block` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_يفالوات_سترينجس` | `pyspelling.filters.javascript.JavaScriptFilter.evaluate_strings` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_يفالوات_ينلين` | `pyspelling.filters.javascript.JavaScriptFilter.evaluate_inline` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جافا_سكريبت_صفّي_يفالوات_ينلين_ذيل` | `pyspelling.filters.javascript.JavaScriptFilter.evaluate_inline_tail` | دالة |
| `بيسبيلينج_فيلتيرس_جافاسكريبت_جلب_بلوجين` | `pyspelling.filters.javascript.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_ساورك_نص` | `pyspelling.filters.SourceText` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_جلب_بلوجين` | `pyspelling.filters.stylesheets.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي` | `pyspelling.filters.stylesheets.StylesheetsFilter` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_جد_كونتينت` | `pyspelling.filters.stylesheets.StylesheetsFilter.find_content` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.stylesheets.StylesheetsFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_سفيلتير` | `pyspelling.filters.stylesheets.StylesheetsFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_سيتوب` | `pyspelling.filters.stylesheets.StylesheetsFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_صفّي` | `pyspelling.filters.stylesheets.StylesheetsFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_فاليدات_خيارات` | `pyspelling.filters.stylesheets.StylesheetsFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_مدّد_سرك` | `pyspelling.filters.stylesheets.StylesheetsFilter.extend_src` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_مدّد_سرك_نص` | `pyspelling.filters.stylesheets.StylesheetsFilter.extend_src_text` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_يفالوات` | `pyspelling.filters.stylesheets.StylesheetsFilter.evaluate` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_يفالوات_بلوك` | `pyspelling.filters.stylesheets.StylesheetsFilter.evaluate_block` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_يفالوات_ينلين` | `pyspelling.filters.stylesheets.StylesheetsFilter.evaluate_inline` | دالة |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ستيليشيتس_صفّي_يفالوات_ينلين_ذيل` | `pyspelling.filters.stylesheets.StylesheetsFilter.evaluate_inline_tail` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي` | `pyspelling.filters.Filter` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_سفيلتير` | `pyspelling.filters.Filter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_صفّي` | `pyspelling.filters.Filter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_كونتينت_تشيك` | `pyspelling.filters.Filter.content_check` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_نورم_نل` | `pyspelling.filters.Filter.norm_nl` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_هيدير_تشيك` | `pyspelling.filters.Filter.header_check` | دالة |
| `بيسبيلينج_فيلتيرس_صفّي_يملك_بوم` | `pyspelling.filters.Filter.has_bom` | دالة |
| `بيسبيلينج_فيلتيرس_كب_جلب_بلوجين` | `pyspelling.filters.cpp.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي` | `pyspelling.filters.cpp.CppFilter` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_بروسيس_تريجرافس` | `pyspelling.filters.cpp.CppFilter.process_trigraphs` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_جد_كونتينت` | `pyspelling.filters.cpp.CppFilter.find_content` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.cpp.CppFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_جلب_نص_نوع` | `pyspelling.filters.cpp.CppFilter.get_string_type` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_جلب_ينكودينج_اسم` | `pyspelling.filters.cpp.CppFilter.get_encoding_name` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_سفيلتير` | `pyspelling.filters.cpp.CppFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_سيتوب` | `pyspelling.filters.cpp.CppFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_صفّي` | `pyspelling.filters.cpp.CppFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_طابق_نص` | `pyspelling.filters.cpp.CppFilter.match_string` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_فاليدات_خيارات` | `pyspelling.filters.cpp.CppFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_مدّد_سرك` | `pyspelling.filters.cpp.CppFilter.extend_src` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_مدّد_سرك_نص` | `pyspelling.filters.cpp.CppFilter.extend_src_text` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفال_نص_نوع` | `pyspelling.filters.cpp.CppFilter.eval_string_type` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات` | `pyspelling.filters.cpp.CppFilter.evaluate` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_بلوك` | `pyspelling.filters.cpp.CppFilter.evaluate_block` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_سترينجس` | `pyspelling.filters.cpp.CppFilter.evaluate_strings` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_نورمال` | `pyspelling.filters.cpp.CppFilter.evaluate_normal` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_ونيكود` | `pyspelling.filters.cpp.CppFilter.evaluate_unicode` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_ينلين` | `pyspelling.filters.cpp.CppFilter.evaluate_inline` | دالة |
| `بيسبيلينج_فيلتيرس_كب_كب_صفّي_يفالوات_ينلين_ذيل` | `pyspelling.filters.cpp.CppFilter.evaluate_inline_tail` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_جلب_بلوجين` | `pyspelling.filters.xml.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي` | `pyspelling.filters.xml.XmlFilter` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_إلى_نص` | `pyspelling.filters.xml.XmlFilter.to_text` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_اسحب_بلوك` | `pyspelling.filters.xml.XmlFilter.pop_block` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_جلب_آخر_ديسيندانت` | `pyspelling.filters.xml.XmlFilter.get_last_descendant` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.xml.XmlFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_ريسيت` | `pyspelling.filters.xml.XmlFilter.reset` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_سفيلتير` | `pyspelling.filters.xml.XmlFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_سيتوب` | `pyspelling.filters.xml.XmlFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_صفّي` | `pyspelling.filters.xml.XmlFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_ضبط_بلوك` | `pyspelling.filters.xml.XmlFilter.set_block` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_فورمات_بلوكس` | `pyspelling.filters.xml.XmlFilter.format_blocks` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_كونستروكت_سيليكتور` | `pyspelling.filters.xml.XmlFilter.construct_selector` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_هل_بريك_تاج` | `pyspelling.filters.xml.XmlFilter.is_break_tag` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_هيدير_تشيك` | `pyspelling.filters.xml.XmlFilter.header_check` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_يكستراكت_اتريبوتيس` | `pyspelling.filters.xml.XmlFilter.extract_attributes` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_يكستراكت_تاج_ميتاداتا` | `pyspelling.filters.xml.XmlFilter.extract_tag_metadata` | دالة |
| `بيسبيلينج_فيلتيرس_كسمل_كسمل_صفّي_يكستراكت_نص` | `pyspelling.filters.xml.XmlFilter.extract_string` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_جلب_بلوجين` | `pyspelling.filters.context.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي` | `pyspelling.filters.context.ContextFilter` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.context.ContextFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي_سفيلتير` | `pyspelling.filters.context.ContextFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي_سيتوب` | `pyspelling.filters.context.ContextFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي_صفّي` | `pyspelling.filters.context.ContextFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_كونتيكست_كونتيكست_صفّي_فاليدات_خيارات` | `pyspelling.filters.context.ContextFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_جلب_بلوجين` | `pyspelling.filters.markdown.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_ماركدون_صفّي` | `pyspelling.filters.markdown.MarkdownFilter` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_ماركدون_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.markdown.MarkdownFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_ماركدون_صفّي_سفيلتير` | `pyspelling.filters.markdown.MarkdownFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_ماركدون_صفّي_سيتوب` | `pyspelling.filters.markdown.MarkdownFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_ماركدون_ماركدون_صفّي_صفّي` | `pyspelling.filters.markdown.MarkdownFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_نص_جلب_بلوجين` | `pyspelling.filters.text.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي` | `pyspelling.filters.text.TextFilter` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.text.TextFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_سفيلتير` | `pyspelling.filters.text.TextFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_سيتوب` | `pyspelling.filters.text.TextFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_صفّي` | `pyspelling.filters.text.TextFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_فاليدات_خيارات` | `pyspelling.filters.text.TextFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_نص_نص_صفّي_كونفيرت` | `pyspelling.filters.text.TextFilter.convert` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_جلب_بلوجين` | `pyspelling.filters.html.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي` | `pyspelling.filters.html.HtmlFilter` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.html.HtmlFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_جلب_كلاسيس` | `pyspelling.filters.html.HtmlFilter.get_classes` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_سيتوب` | `pyspelling.filters.html.HtmlFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_فاليدات_خيارات` | `pyspelling.filters.html.HtmlFilter.validate_options` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_فورمات_بلوكس` | `pyspelling.filters.html.HtmlFilter.format_blocks` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_كونستروكت_سيليكتور` | `pyspelling.filters.html.HtmlFilter.construct_selector` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_هل_بريك_تاج` | `pyspelling.filters.html.HtmlFilter.is_break_tag` | دالة |
| `بيسبيلينج_فيلتيرس_هتمل_هتمل_صفّي_هيدير_تشيك` | `pyspelling.filters.html.HtmlFilter.header_check` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_جلب_بلوجين` | `pyspelling.filters.odf.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي` | `pyspelling.filters.odf.OdfFilter` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_جلب_اضمم_كونتينت` | `pyspelling.filters.odf.OdfFilter.get_zip_content` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.odf.OdfFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_جلب_سوب_نود` | `pyspelling.filters.odf.OdfFilter.get_sub_node` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_جلب_كونتينت` | `pyspelling.filters.odf.OdfFilter.get_content` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_ديتيرمين_ملف_نوع` | `pyspelling.filters.odf.OdfFilter.determine_file_type` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_ريسيت` | `pyspelling.filters.odf.OdfFilter.reset` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_سفيلتير` | `pyspelling.filters.odf.OdfFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_سوفت_بريك` | `pyspelling.filters.odf.OdfFilter.soft_break` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_سيتوب` | `pyspelling.filters.odf.OdfFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_صفّي` | `pyspelling.filters.odf.OdfFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_فورمات_بلوكس` | `pyspelling.filters.odf.OdfFilter.format_blocks` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_هل_بريك_تاج` | `pyspelling.filters.odf.OdfFilter.is_break_tag` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_يكستراكت_تاج_ميتاداتا` | `pyspelling.filters.odf.OdfFilter.extract_tag_metadata` | دالة |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_يملك_بوم` | `pyspelling.filters.odf.OdfFilter.has_bom` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_URL_صفّي` | `pyspelling.filters.url.URLFilter` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_URL_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.url.URLFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_URL_صفّي_سفيلتير` | `pyspelling.filters.url.URLFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_URL_صفّي_سيتوب` | `pyspelling.filters.url.URLFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_URL_صفّي_صفّي` | `pyspelling.filters.url.URLFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_ورل_جلب_بلوجين` | `pyspelling.filters.url.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_جلب_بلوجين` | `pyspelling.filters.ooxml.get_plugin` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي` | `pyspelling.filters.ooxml.OoxmlFilter` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_جلب_افتراضي_إعداد` | `pyspelling.filters.ooxml.OoxmlFilter.get_default_config` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_جلب_سوب_نود` | `pyspelling.filters.ooxml.OoxmlFilter.get_sub_node` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_جلب_كونتيكست` | `pyspelling.filters.ooxml.OoxmlFilter.get_context` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_ديتيرمين_ملف_نوع` | `pyspelling.filters.ooxml.OoxmlFilter.determine_file_type` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_سفيلتير` | `pyspelling.filters.ooxml.OoxmlFilter.sfilter` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_سوفت_بريك` | `pyspelling.filters.ooxml.OoxmlFilter.soft_break` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_سيتوب` | `pyspelling.filters.ooxml.OoxmlFilter.setup` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_صفّي` | `pyspelling.filters.ooxml.OoxmlFilter.filter` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_كونتينت_تشيك` | `pyspelling.filters.ooxml.OoxmlFilter.content_check` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_هل_بريك_تاج` | `pyspelling.filters.ooxml.OoxmlFilter.is_break_tag` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_هيدير_تشيك` | `pyspelling.filters.ooxml.OoxmlFilter.header_check` | دالة |
| `بيسبيلينج_فيلتيرس_وكسمل_وكسمل_صفّي_يملك_بوم` | `pyspelling.filters.ooxml.OoxmlFilter.has_bom` | دالة |
| `بيسبيلينج_هونسبيل` | `pyspelling.Hunspell` | دالة |
| `بيسبيلينج_هونسبيل_جلب_خيارات` | `pyspelling.Hunspell.get_options` | دالة |
| `بيسبيلينج_هونسبيل_سبيل_تشيك_نو_بيبيلين` | `pyspelling.Hunspell.spell_check_no_pipeline` | دالة |
| `بيسبيلينج_هونسبيل_سيتوب_ديكتيوناري` | `pyspelling.Hunspell.setup_dictionary` | دالة |
| `بيسبيلينج_هونسبيل_سيتوب_كوماند` | `pyspelling.Hunspell.setup_command` | دالة |
| `بيسبيلينج_هونسبيل_كومبيل_ديكتيوناري` | `pyspelling.Hunspell.compile_dictionary` | دالة |
| `بيسبيلينج_وتيل_استدعاء` | `pyspelling.util.call` | دالة |
| `بيسبيلينج_وتيل_استدعاء_سبيلتشيكير` | `pyspelling.util.call_spellchecker` | دالة |
| `بيسبيلينج_وتيل_اقرأ_إعداد` | `pyspelling.util.read_config` | دالة |
| `بيسبيلينج_وتيل_جلب_بروسيس` | `pyspelling.util.get_process` | دالة |
| `بيسبيلينج_وتيل_جلب_بروسيس_اوتبوت` | `pyspelling.util.get_process_output` | دالة |
| `بيسبيلينج_وتيل_ديبريكاتيد` | `pyspelling.util.deprecated` | دالة |
| `بيسبيلينج_وتيل_عشوائي_اسم_جين` | `pyspelling.util.random_name_gen` | دالة |
| `بيسبيلينج_وتيل_وارن_ديبريكاتيد` | `pyspelling.util.warn_deprecated` | دالة |
| `بيسبيلينج_وتيل_يامل_حمّل` | `pyspelling.util.yaml_load` | دالة |
| `بيسبيلينج_STEP_ERROR` | `pyspelling.STEP_ERROR` | ثابت |
| `بيسبيلينج_سبيل_تشيكير_ديكتيوناري` | `pyspelling.SpellChecker.DICTIONARY` | ثابت |
| `بيسبيلينج_فلو_كونترول_ALLOW` | `pyspelling.flow_control.ALLOW` | ثابت |
| `بيسبيلينج_فلو_كونترول_HALT` | `pyspelling.flow_control.HALT` | ثابت |
| `بيسبيلينج_فلو_كونترول_SKIP` | `pyspelling.flow_control.SKIP` | ثابت |
| `بيسبيلينج_فلو_كونترول_ويلدكارد_ويلدكارد_فلو_كونترول_فنماتش_FLAGS` | `pyspelling.flow_control.wildcard.WildcardFlowControl.FNMATCH_FLAGS` | ثابت |
| `بيسبيلينج_فيلتيرس_بيثون_FSTR_توكينيز` | `pyspelling.filters.python.FSTR_TOKENIZE` | ثابت |
| `بيسبيلينج_فيلتيرس_بيثون_TSTR_توكينيز` | `pyspelling.filters.python.TSTR_TOKENIZE` | ثابت |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_CLASS` | `pyspelling.filters.python.PythonFilter.CLASS` | ثابت |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_فونكتيون` | `pyspelling.filters.python.PythonFilter.FUNCTION` | ثابت |
| `بيسبيلينج_فيلتيرس_بيثون_بيثون_صفّي_مودول` | `pyspelling.filters.python.PythonFilter.MODULE` | ثابت |
| `بيسبيلينج_فيلتيرس_بيناري_ينكود` | `pyspelling.filters.BINARY_ENCODE` | ثابت |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_CSS` | `pyspelling.filters.stylesheets.CSS` | ثابت |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_SASS` | `pyspelling.filters.stylesheets.SASS` | ثابت |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_SCSS` | `pyspelling.filters.stylesheets.SCSS` | ثابت |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_تارجيتس` | `pyspelling.filters.stylesheets.TARGETS` | ثابت |
| `بيسبيلينج_فيلتيرس_ستيليشيتس_ينلين_كومينتس` | `pyspelling.filters.stylesheets.INLINE_COMMENTS` | ثابت |
| `بيسبيلينج_فيلتيرس_صفّي_CHECK_BOM` | `pyspelling.filters.Filter.CHECK_BOM` | ثابت |
| `بيسبيلينج_فيلتيرس_صفّي_MAX_GUESS_SIZE` | `pyspelling.filters.Filter.MAX_GUESS_SIZE` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_BIG_ينديان` | `pyspelling.filters.cpp.BIG_ENDIAN` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_BIT16` | `pyspelling.filters.cpp.BIT16` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_BIT32` | `pyspelling.filters.cpp.BIT32` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_BIT8` | `pyspelling.filters.cpp.BIT8` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_CPP_نص` | `pyspelling.filters.cpp.CPP_STRING` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_تارجيتس` | `pyspelling.filters.cpp.TARGETS` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_كورينت_ينديان` | `pyspelling.filters.cpp.CURRENT_ENDIAN` | ثابت |
| `بيسبيلينج_فيلتيرس_كب_ليتل_ينديان` | `pyspelling.filters.cpp.LITTLE_ENDIAN` | ثابت |
| `بيسبيلينج_فيلتيرس_كونتيكست_افتراضي_كونتينت` | `pyspelling.filters.context.DEFAULT_CONTENT` | ثابت |
| `بيسبيلينج_فيلتيرس_ودف_ودف_صفّي_FLAGS` | `pyspelling.filters.odf.OdfFilter.FLAGS` | ثابت |
