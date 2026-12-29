Last updated: 2026-12-04

# مكتبة metakernel للغة APL

مكتبة metakernel للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `metakernel`.

## التثبيت

```
عمار مكتبة تحميل metakernel
```

أو من داخل مشروعك:

```apl
استورد metakernel
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `metakernel`، فلازم تكون متسطبة:

```
pip install metakernel
```

## الكلمات اللي بتضيفها

**248 عنصراً عربياً** (الدوال: 240، الثوابت: 8).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ميتاكيرنيل_إعداد_جلب_لوكال_ماجيكس_دير` | `metakernel.config.get_local_magics_dir` | دالة |
| `ميتاكيرنيل_إعداد_جلب_هيستوري_ملف` | `metakernel.config.get_history_file` | دالة |
| `ميتاكيرنيل_بارسير_بارسير` | `metakernel.parser.Parser` | دالة |
| `ميتاكيرنيل_بارسير_بارسير_بارس_كود` | `metakernel.parser.Parser.parse_code` | دالة |
| `ميتاكيرنيل_بارسير_بارسير_يسكاب_مسار` | `metakernel.parser.Parser.escape_path` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_باش_كيرنيل` | `metakernel.process_metakernel.BashKernel` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_باش_كيرنيل_ماك_غلاف` | `metakernel.process_metakernel.BashKernel.makeWrapper` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل` | `metakernel.process_metakernel.ProcessMetaKernel` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل_تشيك_يكسيتكود` | `metakernel.process_metakernel.ProcessMetaKernel.check_exitcode` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل_دو_شوتدون` | `metakernel.process_metakernel.ProcessMetaKernel.do_shutdown` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل_دو_يكسيكوت_ديريكت` | `metakernel.process_metakernel.ProcessMetaKernel.do_execute_direct` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل_ريستارت_كيرنيل` | `metakernel.process_metakernel.ProcessMetaKernel.restart_kernel` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_بروسيس_ميتا_كيرنيل_ماك_غلاف` | `metakernel.process_metakernel.ProcessMetaKernel.makeWrapper` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_ديناميك_كيرنيل` | `metakernel.process_metakernel.DynamicKernel` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_ديناميك_كيرنيل_ماك_غلاف` | `metakernel.process_metakernel.DynamicKernel.makeWrapper` | دالة |
| `ميتاكيرنيل_بروسيس_ميتاكيرنيل_نص_اوتبوت` | `metakernel.process_metakernel.TextOutput` | دالة |
| `ميتاكيرنيل_بيكسبيكت_سباون` | `metakernel.pexpect.spawn` | دالة |
| `ميتاكيرنيل_بيكسبيكت_وهيتش` | `metakernel.pexpect.which` | دالة |
| `ميتاكيرنيل_ديسبلي_امسح_اوتبوت` | `metakernel.display.clear_output` | دالة |
| `ميتاكيرنيل_ديسبلي_ديسبلي` | `metakernel.display.display` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف` | `metakernel.replwrap.REPLWrapper` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف_تيرمينات` | `metakernel.replwrap.REPLWrapper.terminate` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف_سيندلين` | `metakernel.replwrap.REPLWrapper.sendline` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف_شغّل_كوماند` | `metakernel.replwrap.REPLWrapper.run_command` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف_ضبط_برومبت` | `metakernel.replwrap.REPLWrapper.set_prompt` | دالة |
| `ميتاكيرنيل_ريبلوراب_REPL_غلاف_ينتيروبت` | `metakernel.replwrap.REPLWrapper.interrupt` | دالة |
| `ميتاكيرنيل_ريبلوراب_باش` | `metakernel.replwrap.bash` | دالة |
| `ميتاكيرنيل_ريبلوراب_بويرشيل` | `metakernel.replwrap.powershell` | دالة |
| `ميتاكيرنيل_ريبلوراب_بيثون` | `metakernel.replwrap.python` | دالة |
| `ميتاكيرنيل_ريبلوراب_ستريب_براكيتينج` | `metakernel.replwrap.strip_bracketing` | دالة |
| `ميتاكيرنيل_ماجيك_جلب_يبيثون` | `metakernel.magic.get_ipython` | دالة |
| `ميتاكيرنيل_ماجيك_خيار` | `metakernel.magic.option` | دالة |
| `ميتاكيرنيل_ماجيك_ريجيستير_سطر_ماجيك` | `metakernel.magic.register_line_magic` | دالة |
| `ميتاكيرنيل_ماجيك_ريجيستير_سيل_ماجيك` | `metakernel.magic.register_cell_magic` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك` | `metakernel.magic.Magic` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_استدعاء_ماجيك` | `metakernel.magic.Magic.call_magic` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_بوست_بروسيس` | `metakernel.magic.Magic.post_process` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_ارجس` | `metakernel.magic.Magic.get_args` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_كود` | `metakernel.magic.Magic.get_code` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_كومبليتيونس` | `metakernel.magic.Magic.get_completions` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_ماجيكس` | `metakernel.magic.Magic.get_magics` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_هيلب` | `metakernel.magic.Magic.get_help` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_جلب_هيلب_عند` | `metakernel.magic.Magic.get_help_on` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_خيار_بارسير` | `metakernel.magic.MagicOptionParser` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_خيار_بارسير_خطأ` | `metakernel.magic.MagicOptionParser.error` | دالة |
| `ميتاكيرنيل_ماجيك_ماجيك_خيار_بارسير_يكسيت` | `metakernel.magic.MagicOptionParser.exit` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي` | `metakernel.magics.activity_magic.Activity` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_إنشاء_ويدجيت` | `metakernel.magics.activity_magic.Activity.create_widget` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_حمّل` | `metakernel.magics.activity_magic.Activity.load` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_حمّل_جسون` | `metakernel.magics.activity_magic.Activity.load_json` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ريندير` | `metakernel.magics.activity_magic.Activity.render` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ضبط_كويستيون` | `metakernel.magics.activity_magic.Activity.set_question` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ضبط_يد` | `metakernel.magics.activity_magic.Activity.set_id` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ماجيك` | `metakernel.magics.activity_magic.ActivityMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ماجيك_سطر_اكتيفيتي` | `metakernel.magics.activity_magic.ActivityMagic.line_activity` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_ماجيك_سيل_اكتيفيتي` | `metakernel.magics.activity_magic.ActivityMagic.cell_activity` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_هاندل_التالي` | `metakernel.magics.activity_magic.Activity.handle_next` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_هاندل_بريف` | `metakernel.magics.activity_magic.Activity.handle_prev` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_هاندل_ريسولتس` | `metakernel.magics.activity_magic.Activity.handle_results` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_هاندل_سوبميت` | `metakernel.magics.activity_magic.Activity.handle_submit` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_اكتيفيتي_وس_كويستيون` | `metakernel.magics.activity_magic.Activity.use_question` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_تاوتش` | `metakernel.magics.activity_magic.touch` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.activity_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.activity_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_اكتيفيتي_ماجيك_كويستيون` | `metakernel.magics.activity_magic.Question` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك` | `metakernel.magics.parallel_magic.ParallelMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك_بوست_بروسيس` | `metakernel.magics.parallel_magic.ParallelMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك_سطر_باراليل` | `metakernel.magics.parallel_magic.ParallelMagic.line_parallel` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك_سطر_بكس` | `metakernel.magics.parallel_magic.ParallelMagic.line_px` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك_سطر_بماب` | `metakernel.magics.parallel_magic.ParallelMagic.line_pmap` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_باراليل_ماجيك_سيل_بكس` | `metakernel.magics.parallel_magic.ParallelMagic.cell_px` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.parallel_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_باراليل_ماجيك_شريحة` | `metakernel.magics.parallel_magic.Slice` | دالة |
| `ميتاكيرنيل_ماجيكس_بروسيسينج_ماجيك_بروسيسينج_ماجيك` | `metakernel.magics.processing_magic.ProcessingMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_بروسيسينج_ماجيك_بروسيسينج_ماجيك_سيل_بروسيسينج` | `metakernel.magics.processing_magic.ProcessingMagic.cell_processing` | دالة |
| `ميتاكيرنيل_ماجيكس_بروسيسينج_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.processing_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بروسيسينج_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.processing_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_برين_ماجيك_برين_ماجيك` | `metakernel.magics.brain_magic.BrainMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_برين_ماجيك_برين_ماجيك_سيل_برين` | `metakernel.magics.brain_magic.BrainMagic.cell_brain` | دالة |
| `ميتاكيرنيل_ماجيكس_برين_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.brain_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_برين_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.brain_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوت_ماجيك_بلوت_ماجيك` | `metakernel.magics.plot_magic.PlotMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوت_ماجيك_بلوت_ماجيك_سطر_بلوت` | `metakernel.magics.plot_magic.PlotMagic.line_plot` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.plot_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوكلي_ماجيك_بلوكلي_ماجيك` | `metakernel.magics.blockly_magic.BlocklyMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوكلي_ماجيك_بلوكلي_ماجيك_سطر_بلوكلي` | `metakernel.magics.blockly_magic.BlocklyMagic.line_blockly` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوكلي_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.blockly_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بلوكلي_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.blockly_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بيب_ماجيك_بيب_ماجيك` | `metakernel.magics.pipe_magic.PipeMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_بيب_ماجيك_بيب_ماجيك_بوست_بروسيس` | `metakernel.magics.pipe_magic.PipeMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_بيب_ماجيك_بيب_ماجيك_سيل_بيب` | `metakernel.magics.pipe_magic.PipeMagic.cell_pipe` | دالة |
| `ميتاكيرنيل_ماجيكس_بيب_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.pipe_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بيب_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.pipe_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك` | `metakernel.magics.python_magic.PythonMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_بوست_بروسيس` | `metakernel.magics.python_magic.PythonMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_جلب_كومبليتيونس` | `metakernel.magics.python_magic.PythonMagic.get_completions` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_جلب_هيلب_عند` | `metakernel.magics.python_magic.PythonMagic.get_help_on` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_سطر_بيثون` | `metakernel.magics.python_magic.PythonMagic.line_python` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_سيل_بيثون` | `metakernel.magics.python_magic.PythonMagic.cell_python` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_بيثون_ماجيك_يفال` | `metakernel.magics.python_magic.PythonMagic.eval` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.python_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_بيثون_ماجيك_يكسيك_ثين_يفال` | `metakernel.magics.python_magic.exec_then_eval` | دالة |
| `ميتاكيرنيل_ماجيكس_تضمين_ماجيك_تضمين_ماجيك` | `metakernel.magics.include_magic.IncludeMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_تضمين_ماجيك_تضمين_ماجيك_سطر_تضمين` | `metakernel.magics.include_magic.IncludeMagic.line_include` | دالة |
| `ميتاكيرنيل_ماجيكس_تضمين_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.include_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_توتور_ماجيك_توتور_ماجيك` | `metakernel.magics.tutor_magic.TutorMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_توتور_ماجيك_توتور_ماجيك_سيل_توتور` | `metakernel.magics.tutor_magic.TutorMagic.cell_tutor` | دالة |
| `ميتاكيرنيل_ماجيكس_توتور_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.tutor_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_توتور_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.tutor_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_جافاسكريبت_ماجيك_جافاسكريبت_ماجيك` | `metakernel.magics.javascript_magic.JavascriptMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_جافاسكريبت_ماجيك_جافاسكريبت_ماجيك_سطر_جافاسكريبت` | `metakernel.magics.javascript_magic.JavascriptMagic.line_javascript` | دالة |
| `ميتاكيرنيل_ماجيكس_جافاسكريبت_ماجيك_جافاسكريبت_ماجيك_سيل_جافاسكريبت` | `metakernel.magics.javascript_magic.JavascriptMagic.cell_javascript` | دالة |
| `ميتاكيرنيل_ماجيكس_جافاسكريبت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.javascript_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_جلب_ماجيك_جلب_ماجيك` | `metakernel.magics.get_magic.GetMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_جلب_ماجيك_جلب_ماجيك_بوست_بروسيس` | `metakernel.magics.get_magic.GetMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_جلب_ماجيك_جلب_ماجيك_سطر_جلب` | `metakernel.magics.get_magic.GetMagic.line_get` | دالة |
| `ميتاكيرنيل_ماجيكس_جلب_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.get_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_جيجساو_ماجيك_جيجساو_ماجيك` | `metakernel.magics.jigsaw_magic.JigsawMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_جيجساو_ماجيك_جيجساو_ماجيك_سطر_جيجساو` | `metakernel.magics.jigsaw_magic.JigsawMagic.line_jigsaw` | دالة |
| `ميتاكيرنيل_ماجيكس_جيجساو_ماجيك_دونلود` | `metakernel.magics.jigsaw_magic.download` | دالة |
| `ميتاكيرنيل_ماجيكس_جيجساو_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.jigsaw_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_جيجساو_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.jigsaw_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_حمّل_ماجيك_حمّل_ماجيك` | `metakernel.magics.load_magic.LoadMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_حمّل_ماجيك_حمّل_ماجيك_سطر_حمّل` | `metakernel.magics.load_magic.LoadMagic.line_load` | دالة |
| `ميتاكيرنيل_ماجيكس_حمّل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.load_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_دوت_ماجيك_دوت_ماجيك` | `metakernel.magics.dot_magic.DotMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_دوت_ماجيك_دوت_ماجيك_سطر_دوت` | `metakernel.magics.dot_magic.DotMagic.line_dot` | دالة |
| `ميتاكيرنيل_ماجيكس_دوت_ماجيك_دوت_ماجيك_سيل_دوت` | `metakernel.magics.dot_magic.DotMagic.cell_dot` | دالة |
| `ميتاكيرنيل_ماجيكس_دوت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.dot_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_دوت_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.dot_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_دونلود_ماجيك_دونلود` | `metakernel.magics.download_magic.download` | دالة |
| `ميتاكيرنيل_ماجيكس_دونلود_ماجيك_دونلود_ماجيك` | `metakernel.magics.download_magic.DownloadMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_دونلود_ماجيك_دونلود_ماجيك_سطر_دونلود` | `metakernel.magics.download_magic.DownloadMagic.line_download` | دالة |
| `ميتاكيرنيل_ماجيكس_دونلود_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.download_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_دونلود_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.download_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ديبوج_ماجيك_ديبوج_ماجيك` | `metakernel.magics.debug_magic.DebugMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ديبوج_ماجيك_ديبوج_ماجيك_سيل_ديبوج` | `metakernel.magics.debug_magic.DebugMagic.cell_debug` | دالة |
| `ميتاكيرنيل_ماجيكس_ديبوج_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.debug_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ريستارت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.restart_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ريستارت_ماجيك_ريستارت_ماجيك` | `metakernel.magics.restart_magic.RestartMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ريستارت_ماجيك_ريستارت_ماجيك_سطر_ريستارت` | `metakernel.magics.restart_magic.RestartMagic.line_restart` | دالة |
| `ميتاكيرنيل_ماجيكس_ريلود_ماجيكس_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.reload_magics_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ريلود_ماجيكس_ماجيك_ريلود_ماجيكس_ماجيك` | `metakernel.magics.reload_magics_magic.ReloadMagicsMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ريلود_ماجيكس_ماجيك_ريلود_ماجيكس_ماجيك_سطر_ريلود_ماجيكس` | `metakernel.magics.reload_magics_magic.ReloadMagicsMagic.line_reload_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.scheme_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.scheme_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ستشيم_ماجيك` | `metakernel.magics.scheme_magic.SchemeMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ستشيم_ماجيك_بوست_بروسيس` | `metakernel.magics.scheme_magic.SchemeMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ستشيم_ماجيك_سطر_ستشيم` | `metakernel.magics.scheme_magic.SchemeMagic.line_scheme` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ستشيم_ماجيك_سيل_ستشيم` | `metakernel.magics.scheme_magic.SchemeMagic.cell_scheme` | دالة |
| `ميتاكيرنيل_ماجيكس_ستشيم_ماجيك_ستشيم_ماجيك_يفال` | `metakernel.magics.scheme_magic.SchemeMagic.eval` | دالة |
| `ميتاكيرنيل_ماجيكس_شغّل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.run_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_شغّل_ماجيك_شغّل_ماجيك` | `metakernel.magics.run_magic.RunMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_شغّل_ماجيك_شغّل_ماجيك_سطر_شغّل` | `metakernel.magics.run_magic.RunMagic.line_run` | دالة |
| `ميتاكيرنيل_ماجيكس_شو_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.show_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_شو_ماجيك_شو_ماجيك` | `metakernel.magics.show_magic.ShowMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_شو_ماجيك_شو_ماجيك_بوست_بروسيس` | `metakernel.magics.show_magic.ShowMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_شو_ماجيك_شو_ماجيك_سيل_شو` | `metakernel.magics.show_magic.ShowMagic.cell_show` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.shell_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك` | `metakernel.magics.shell_magic.ShellMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_بدء_بروسيس` | `metakernel.magics.shell_magic.ShellMagic.start_process` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_جلب_كومبليتيونس` | `metakernel.magics.shell_magic.ShellMagic.get_completions` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_جلب_هيلب_عند` | `metakernel.magics.shell_magic.ShellMagic.get_help_on` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_سطر_شيل` | `metakernel.magics.shell_magic.ShellMagic.line_shell` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_سيل_شيل` | `metakernel.magics.shell_magic.ShellMagic.cell_shell` | دالة |
| `ميتاكيرنيل_ماجيكس_شيل_ماجيك_شيل_ماجيك_يفال` | `metakernel.magics.shell_magic.ShellMagic.eval` | دالة |
| `ميتاكيرنيل_ماجيكس_ضبط_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.set_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ضبط_ماجيك_ضبط_ماجيك` | `metakernel.magics.set_magic.SetMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ضبط_ماجيك_ضبط_ماجيك_بوست_بروسيس` | `metakernel.magics.set_magic.SetMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_ضبط_ماجيك_ضبط_ماجيك_سطر_ضبط` | `metakernel.magics.set_magic.SetMagic.line_set` | دالة |
| `ميتاكيرنيل_ماجيكس_كد_ماجيك_CD_ماجيك` | `metakernel.magics.cd_magic.CDMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_كد_ماجيك_CD_ماجيك_سطر_كد` | `metakernel.magics.cd_magic.CDMagic.line_cd` | دالة |
| `ميتاكيرنيل_ماجيكس_كد_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.cd_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كونفيرساتيون_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.conversation_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كونفيرساتيون_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.conversation_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كونفيرساتيون_ماجيك_كونفيرساتيون_ماجيك` | `metakernel.magics.conversation_magic.ConversationMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_كونفيرساتيون_ماجيك_كونفيرساتيون_ماجيك_سطر_كونفيرساتيون` | `metakernel.magics.conversation_magic.ConversationMagic.line_conversation` | دالة |
| `ميتاكيرنيل_ماجيكس_كونفيرساتيون_ماجيك_كونفيرساتيون_ماجيك_سيل_كونفيرساتيون` | `metakernel.magics.conversation_magic.ConversationMagic.cell_conversation` | دالة |
| `ميتاكيرنيل_ماجيكس_كونيكت_معلومات_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.connect_info_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كونيكت_معلومات_ماجيك_كونيكت_معلومات_ماجيك` | `metakernel.magics.connect_info_magic.ConnectInfoMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_كونيكت_معلومات_ماجيك_كونيكت_معلومات_ماجيك_سطر_كونيكت_معلومات` | `metakernel.magics.connect_info_magic.ConnectInfoMagic.line_connect_info` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.kernel_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_ريجيستير_يبيثون_ماجيكس` | `metakernel.magics.kernel_magic.register_ipython_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_كيرنيل_ماجيك` | `metakernel.magics.kernel_magic.KernelMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_كيرنيل_ماجيك_بوست_بروسيس` | `metakernel.magics.kernel_magic.KernelMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_كيرنيل_ماجيك_سطر_كس` | `metakernel.magics.kernel_magic.KernelMagic.line_kx` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_كيرنيل_ماجيك_سطر_كيرنيل` | `metakernel.magics.kernel_magic.KernelMagic.line_kernel` | دالة |
| `ميتاكيرنيل_ماجيكس_كيرنيل_ماجيك_كيرنيل_ماجيك_سيل_كس` | `metakernel.magics.kernel_magic.KernelMagic.cell_kx` | دالة |
| `ميتاكيرنيل_ماجيكس_لاتيكس_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.latex_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_لاتيكس_ماجيك_لاتيكس_ماجيك` | `metakernel.magics.latex_magic.LatexMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_لاتيكس_ماجيك_لاتيكس_ماجيك_سطر_لاتيكس` | `metakernel.magics.latex_magic.LatexMagic.line_latex` | دالة |
| `ميتاكيرنيل_ماجيكس_لاتيكس_ماجيك_لاتيكس_ماجيك_سيل_لاتيكس` | `metakernel.magics.latex_magic.LatexMagic.cell_latex` | دالة |
| `ميتاكيرنيل_ماجيكس_لس_ماجيك_LS_ماجيك` | `metakernel.magics.ls_magic.LSMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_لس_ماجيك_LS_ماجيك_بوست_بروسيس` | `metakernel.magics.ls_magic.LSMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_لس_ماجيك_LS_ماجيك_سطر_لس` | `metakernel.magics.ls_magic.LSMagic.line_ls` | دالة |
| `ميتاكيرنيل_ماجيكس_لس_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.ls_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_لسماجيك_ماجيك_LS_ماجيك_ماجيك` | `metakernel.magics.lsmagic_magic.LSMagicMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_لسماجيك_ماجيك_LS_ماجيك_ماجيك_سطر_لسماجيك` | `metakernel.magics.lsmagic_magic.LSMagicMagic.line_lsmagic` | دالة |
| `ميتاكيرنيل_ماجيكس_لسماجيك_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.lsmagic_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ماتبلوتليب_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.matplotlib_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ماتبلوتليب_ماجيك_ماتبلوتليب_ماجيك` | `metakernel.magics.matplotlib_magic.MatplotlibMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ماتبلوتليب_ماجيك_ماتبلوتليب_ماجيك_سطر_ماتبلوتليب` | `metakernel.magics.matplotlib_magic.MatplotlibMagic.line_matplotlib` | دالة |
| `ميتاكيرنيل_ماجيكس_ماجيك_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.magic_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ماجيك_ماجيك_ماجيك_ماجيك` | `metakernel.magics.magic_magic.MagicMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ماجيك_ماجيك_ماجيك_ماجيك_جلب_ماجيك` | `metakernel.magics.magic_magic.MagicMagic.get_magic` | دالة |
| `ميتاكيرنيل_ماجيكس_ماجيك_ماجيك_ماجيك_ماجيك_سطر_ماجيك` | `metakernel.magics.magic_magic.MagicMagic.line_magic` | دالة |
| `ميتاكيرنيل_ماجيكس_ماكرو_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.macro_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ماكرو_ماجيك_ماكرو_ماجيك` | `metakernel.magics.macro_magic.MacroMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ماكرو_ماجيك_ماكرو_ماجيك_سطر_ماكرو` | `metakernel.magics.macro_magic.MacroMagic.line_macro` | دالة |
| `ميتاكيرنيل_ماجيكس_ماكرو_ماجيك_ماكرو_ماجيك_سيل_ماكرو` | `metakernel.magics.macro_magic.MacroMagic.cell_macro` | دالة |
| `ميتاكيرنيل_ماجيكس_ملف_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.file_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ملف_ماجيك_ملف_ماجيك` | `metakernel.magics.file_magic.FileMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ملف_ماجيك_ملف_ماجيك_سيل_ملف` | `metakernel.magics.file_magic.FileMagic.cell_file` | دالة |
| `ميتاكيرنيل_ماجيكس_هتمل_ماجيك_HTML_ماجيك` | `metakernel.magics.html_magic.HTMLMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_هتمل_ماجيك_HTML_ماجيك_سطر_هتمل` | `metakernel.magics.html_magic.HTMLMagic.line_html` | دالة |
| `ميتاكيرنيل_ماجيكس_هتمل_ماجيك_HTML_ماجيك_سيل_هتمل` | `metakernel.magics.html_magic.HTMLMagic.cell_html` | دالة |
| `ميتاكيرنيل_ماجيكس_هتمل_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.html_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.help_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_هيلب_ماجيك` | `metakernel.magics.help_magic.HelpMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_هيلب_ماجيك_جلب_نص_هيلب_عند` | `metakernel.magics.help_magic.HelpMagic.get_text_help_on` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_هيلب_ماجيك_سطر_هيلب` | `metakernel.magics.help_magic.HelpMagic.line_help` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_هيلب_ماجيك_سيل_هيلب` | `metakernel.magics.help_magic.HelpMagic.cell_help` | دالة |
| `ميتاكيرنيل_ماجيكس_هيلب_ماجيك_هيلب_ماجيك_هيلب_سترينجس` | `metakernel.magics.help_magic.HelpMagic.help_strings` | دالة |
| `ميتاكيرنيل_ماجيكس_وقت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.time_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_وقت_ماجيك_وقت_ماجيك` | `metakernel.magics.time_magic.TimeMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_وقت_ماجيك_وقت_ماجيك_بوست_بروسيس` | `metakernel.magics.time_magic.TimeMagic.post_process` | دالة |
| `ميتاكيرنيل_ماجيكس_وقت_ماجيك_وقت_ماجيك_سيل_وقت` | `metakernel.magics.time_magic.TimeMagic.cell_time` | دالة |
| `ميتاكيرنيل_ماجيكس_يديت_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.edit_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_يديت_ماجيك_يديت_ماجيك` | `metakernel.magics.edit_magic.EditMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_يديت_ماجيك_يديت_ماجيك_سطر_يديت` | `metakernel.magics.edit_magic.EditMagic.line_edit` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.install_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ماجيك_دونلود` | `metakernel.magics.install_magic_magic.download` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ماجيك_ريجيستير_ماجيكس` | `metakernel.magics.install_magic_magic.register_magics` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ماجيك_ينستال_ماجيك_ماجيك` | `metakernel.magics.install_magic_magic.InstallMagicMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ماجيك_ينستال_ماجيك_ماجيك_سطر_ينستال_ماجيك` | `metakernel.magics.install_magic_magic.InstallMagicMagic.line_install_magic` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ينستال_ماجيك` | `metakernel.magics.install_magic.InstallMagic` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ينستال_ماجيك_سطر_ينستال` | `metakernel.magics.install_magic.InstallMagic.line_install` | دالة |
| `ميتاكيرنيل_ماجيكس_ينستال_ماجيك_ينستال_ماجيك_ينابل_يكستينسيون` | `metakernel.magics.install_magic.InstallMagic.enable_extension` | دالة |
| `ميتاكيرنيل_و` | `metakernel.u` | دالة |
| `ميتاكيرنيل_وتيلس_أضف_دوكس` | `metakernel.utils.add_docs` | دالة |
| `ميتاكيرنيل_بارسير_FUNC_CALL_REGEX` | `metakernel.parser.FUNC_CALL_REGEX` | ثابت |
| `ميتاكيرنيل_بارسير_HELP_سوفيكس` | `metakernel.parser.HELP_SUFFIX` | ثابت |
| `ميتاكيرنيل_بارسير_يدينتيفير_REGEX` | `metakernel.parser.IDENTIFIER_REGEX` | ثابت |
| `ميتاكيرنيل_بيكسبيكت_بيكسبيكت_DIR` | `metakernel.pexpect.PEXPECT_DIR` | ثابت |
| `ميتاكيرنيل_ريبلوراب_بيكسبيكت_STDIN_برومبت` | `metakernel.replwrap.PEXPECT_STDIN_PROMPT` | ثابت |
| `ميتاكيرنيل_ريبلوراب_بيكسبيكت_برومبت` | `metakernel.replwrap.PEXPECT_PROMPT` | ثابت |
| `ميتاكيرنيل_ريبلوراب_بيكسبيكت_كونتينواتيون_برومبت` | `metakernel.replwrap.PEXPECT_CONTINUATION_PROMPT` | ثابت |
| `ميتاكيرنيل_ماجيك_TYPE_تشيكينج` | `metakernel.magic.TYPE_CHECKING` | ثابت |
