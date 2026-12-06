# مكتبة behavex للغة APL

مكتبة behavex للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `behavex`.

## التثبيت

```
عمار مكتبة تحميل behavex
```

أو من داخل مشروعك:

```apl
استورد behavex
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `behavex`، فلازم تكون متسطبة:

```
pip install behavex
```

## الكلمات اللي بتضيفها

**159 عنصراً عربياً** (الدوال: 153، الثوابت: 6).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيهافيكس_ارجومينتس_بارس_ارجومينتس` | `behavex.arguments.parse_arguments` | دالة |
| `بيهافيكس_ارجومينتس_جلب_بيهافيكس_فيرسيون` | `behavex.arguments.get_behavex_version` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_إلى_نص_قائمة` | `behavex.outputs.jinja_mgr.to_string_list` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_إنشاء_تاجس_ضبط` | `behavex.outputs.jinja_mgr.create_tags_set` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_تيمبلات_هاندلير` | `behavex.outputs.jinja_mgr.TemplateHandler` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_تيمبلات_هاندلير_أضف_صفّي` | `behavex.outputs.jinja_mgr.TemplateHandler.add_filter` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_تيمبلات_هاندلير_جلب_تيمبلات` | `behavex.outputs.jinja_mgr.TemplateHandler.get_template` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_تيمبلات_هاندلير_جلب_فيلتيرس` | `behavex.outputs.jinja_mgr.TemplateHandler.get_filters` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_تيمبلات_هاندلير_ريندير_تيمبلات` | `behavex.outputs.jinja_mgr.TemplateHandler.render_template` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_جلب_أسطر_استثناء` | `behavex.outputs.jinja_mgr.get_lines_exception` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_جلب_ريلاتيف_يكسترا_لوجس_مسار` | `behavex.outputs.jinja_mgr.get_relative_extra_logs_path` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_جلب_مسار_يكسترا_لوجس` | `behavex.outputs.jinja_mgr.get_path_extra_logs` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_جلب_يكسترا_لوجس_ملف` | `behavex.outputs.jinja_mgr.get_extra_logs_file` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_كلين_حرف` | `behavex.outputs.jinja_mgr.clean_char` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_كلين_ينفاليد_كسمل_تشارس` | `behavex.outputs.jinja_mgr.clean_invalid_xml_chars` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_نورماليز_مسار` | `behavex.outputs.jinja_mgr.normalize_path` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_يسكاب_كداتا` | `behavex.outputs.jinja_mgr.escape_cdata` | دالة |
| `بيهافيكس_اوتبوتس_جينجا_مجر_ينفاليد_كسمل_احذف` | `behavex.outputs.jinja_mgr.invalid_xml_remove` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_جسون_أضف_ستيب_معلومات` | `behavex.outputs.report_json.add_step_info` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_جسون_أضف_ستيب_معلومات_باكجراوند` | `behavex.outputs.report_json.add_step_info_background` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_جسون_بروسيس_ستيب_ديفينيتيون` | `behavex.outputs.report_json.process_step_definition` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_جسون_جينيرات_جسون_ريبورت` | `behavex.outputs.report_json.generate_json_report` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_جسون_جينيرات_يكسيكوتيون_معلومات` | `behavex.outputs.report_json.generate_execution_info` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_كسمل_جينيرات_جونيت_كسمل_فيلينام` | `behavex.outputs.report_xml.generate_junit_xml_filename` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_كسمل_يكسبورت_فيتور_إلى_كسمل` | `behavex.outputs.report_xml.export_feature_to_xml` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_هتمل_جلب_قيمة_فيلتيرس` | `behavex.outputs.report_html.get_value_filters` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_هتمل_جلب_ميتريكس_فاريابليس` | `behavex.outputs.report_html.get_metrics_variables` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_هتمل_جينيرات_ريبورت` | `behavex.outputs.report_html.generate_report` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_هتمل_يكسبورت_إلى_هتمل_تابل_سوماري` | `behavex.outputs.report_html.export_to_html_table_summary` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_هتمل_يكسبورت_نتيجة_إلى_هتمل` | `behavex.outputs.report_html.export_result_to_html` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_إعادة_محاولة_ملف_وبيراتيون` | `behavex.outputs.report_utils.retry_file_operation` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_إنشاء_سجل_مسار` | `behavex.outputs.report_utils.create_log_path` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_انسخ_بوتستراب_هتمل_جينيراتور` | `behavex.outputs.report_utils.copy_bootstrap_html_generator` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_بريتي_برينت_وقت` | `behavex.outputs.report_utils.pretty_print_time` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جاثير_ستيبس` | `behavex.outputs.report_utils.gather_steps` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جاثير_ستيبس_ويث_ديفينيتيون` | `behavex.outputs.report_utils.gather_steps_with_definition` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جاثير_يرورس` | `behavex.outputs.report_utils.gather_errors` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_تيست_يكسيكوتيون_تاجس` | `behavex.outputs.report_utils.get_test_execution_tags` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_خطأ_ميساج` | `behavex.outputs.report_utils.get_error_message` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_ساف_فونكتيون` | `behavex.outputs.report_utils.get_save_function` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_سوماري_ديفينيتيون` | `behavex.outputs.report_utils.get_summary_definition` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_نص_هاش` | `behavex.outputs.report_utils.get_string_hash` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_وفيرال_ستاتوس` | `behavex.outputs.report_utils.get_overall_status` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_جلب_ينفيرونمينت_ديتيلس` | `behavex.outputs.report_utils.get_environment_details` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_ريسولفينج_نوع` | `behavex.outputs.report_utils.resolving_type` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_ستاتوس_ويث_هوك_يرورس_اس_خطأ` | `behavex.outputs.report_utils.status_with_hook_errors_as_error` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_ستريب_انسي_كوديس` | `behavex.outputs.report_utils.strip_ansi_codes` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_طابق_فور_يكسيكوتيون` | `behavex.outputs.report_utils.match_for_execution` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_طابق_فور_يكسيكوتيون_ف_1` | `behavex.outputs.report_utils.match_for_execution_v1` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_طابق_فور_يكسيكوتيون_ف_2` | `behavex.outputs.report_utils.match_for_execution_v2` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_كالكولات_ستاتوس` | `behavex.outputs.report_utils.calculate_status` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_نص` | `behavex.outputs.report_utils.text` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_نورماليز_فيلينام` | `behavex.outputs.report_utils.normalize_filename` | دالة |
| `بيهافيكس_اوتبوتس_ريبورت_وتيلس_نورماليز_مسار` | `behavex.outputs.report_utils.normalize_path` | دالة |
| `بيهافيكس_اوتبوتس_فورماتير_ماناجير_فورماتير_ماناجير` | `behavex.outputs.formatter_manager.FormatterManager` | دالة |
| `بيهافيكس_اوتبوتس_فورماتير_ماناجير_فورماتير_ماناجير_جلب_فورماتير_اوتبوت_دير` | `behavex.outputs.formatter_manager.FormatterManager.get_formatter_output_dir` | دالة |
| `بيهافيكس_اوتبوتس_فورماتير_ماناجير_فورماتير_ماناجير_حمّل_فورماتير` | `behavex.outputs.formatter_manager.FormatterManager.load_formatter` | دالة |
| `بيهافيكس_اوتبوتس_فورماتير_ماناجير_فورماتير_ماناجير_فورمات_ريسولتس` | `behavex.outputs.formatter_manager.FormatterManager.format_results` | دالة |
| `بيهافيكس_بروجريس_بار_بروجريس_بار` | `behavex.progress_bar.ProgressBar` | دالة |
| `بيهافيكس_بروجريس_بار_بروجريس_بار_بدء` | `behavex.progress_bar.ProgressBar.start` | دالة |
| `بيهافيكس_بروجريس_بار_بروجريس_بار_حدّث` | `behavex.progress_bar.ProgressBar.update` | دالة |
| `بيهافيكس_بروجريس_بار_بروجريس_بار_فينيش` | `behavex.progress_bar.ProgressBar.finish` | دالة |
| `بيهافيكس_بروجريس_بار_جلب_بروجريس_تشارس` | `behavex.progress_bar.get_progress_chars` | دالة |
| `بيهافيكس_جلوبال_فارس_جلوبال_فارس` | `behavex.global_vars.GlobalVars` | دالة |
| `بيهافيكس_رونير_إنشاء_سيناريو_سطر_ريفيرينسيس` | `behavex.runner.create_scenario_line_references` | دالة |
| `بيهافيكس_رونير_احذف_تيمبوراري_فيليس` | `behavex.runner.remove_temporary_files` | دالة |
| `بيهافيكس_رونير_بروسيسينج_كسمل_فيتور` | `behavex.runner.processing_xml_feature` | دالة |
| `بيهافيكس_رونير_برينت_يكسيكوتيون_سوماري` | `behavex.runner.print_execution_summary` | دالة |
| `بيهافيكس_رونير_سيتوب_رونينج_فيلوريس` | `behavex.runner.setup_running_failures` | دالة |
| `بيهافيكس_رونير_شغّل` | `behavex.runner.run` | دالة |
| `بيهافيكس_رونير_صفّي_فيتور_يكسيكوتيد` | `behavex.runner.filter_feature_executed` | دالة |
| `بيهافيكس_رونير_ضبط_ارجس_كابتوريس` | `behavex.runner.set_args_captures` | دالة |
| `بيهافيكس_رونير_لاونتش_بيهافيكس` | `behavex.runner.launch_behavex` | دالة |
| `بيهافيكس_رونير_لاونتش_حسب_سيناريو` | `behavex.runner.launch_by_scenario` | دالة |
| `بيهافيكس_رونير_لاونتش_حسب_فيتور` | `behavex.runner.launch_by_feature` | دالة |
| `بيهافيكس_رونير_مين` | `behavex.runner.main` | دالة |
| `بيهافيكس_رونير_نوتيفي_ميسينج_فيتوريس` | `behavex.runner.notify_missing_features` | دالة |
| `بيهافيكس_رونير_وراب_وب_بروسيس_بولس` | `behavex.runner.wrap_up_process_pools` | دالة |
| `بيهافيكس_رونير_يكسيكوت_تيستس` | `behavex.runner.execute_tests` | دالة |
| `بيهافيكس_رونير_ينيت_مولتيبروسيسينج` | `behavex.runner.init_multiprocessing` | دالة |
| `بيهافيكس_كونتيكست_بيهاف_X_كونتيكست` | `behavex.context.BehaveXContext` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل` | `behavex.conf_mgr.ConfigRun` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_بريبار_ينفيرونمينت` | `behavex.conf_mgr.ConfigRun.prepare_environment` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_جلب_بارام` | `behavex.conf_mgr.ConfigRun.get_param` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_جلب_بارام_إعداد` | `behavex.conf_mgr.ConfigRun.get_param_config` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_جلب_ينف` | `behavex.conf_mgr.ConfigRun.get_env` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_ضبط_ارجس` | `behavex.conf_mgr.ConfigRun.set_args` | دالة |
| `بيهافيكس_كونف_مجر_إعداد_شغّل_ضبط_ينف` | `behavex.conf_mgr.ConfigRun.set_env` | دالة |
| `بيهافيكس_كونف_مجر_جلب_إعداد` | `behavex.conf_mgr.get_config` | دالة |
| `بيهافيكس_كونف_مجر_جلب_بارام` | `behavex.conf_mgr.get_param` | دالة |
| `بيهافيكس_كونف_مجر_جلب_ينف` | `behavex.conf_mgr.get_env` | دالة |
| `بيهافيكس_كونف_مجر_ضبط_ينف` | `behavex.conf_mgr.set_env` | دالة |
| `بيهافيكس_وتيلس_إنشاء_كوستوم_سجل_وهين_كاليد` | `behavex.utils.create_custom_log_when_called` | دالة |
| `بيهافيكس_وتيلس_إنشاء_يكسيكوتيون_كومبليت_رد_نداء_فونكتيون` | `behavex.utils.create_execution_complete_callback_function` | دالة |
| `بيهافيكس_وتيلس_اربط_ستيب_ديفينيتيونس` | `behavex.utils.join_step_definitions` | دالة |
| `بيهافيكس_وتيلس_اربط_سيناريو_ريبورتس` | `behavex.utils.join_scenario_reports` | دالة |
| `بيهافيكس_وتيلس_اربط_فيتور_ريبورتس` | `behavex.utils.join_feature_reports` | دالة |
| `بيهافيكس_وتيلس_اربط_قائمة_قاموس` | `behavex.utils.join_list_dict` | دالة |
| `بيهافيكس_وتيلس_انسخ_بوتستراب_هتمل_جينيراتور` | `behavex.utils.copy_bootstrap_html_generator` | دالة |
| `بيهافيكس_وتيلس_برينت_باراليل` | `behavex.utils.print_parallel` | دالة |
| `بيهافيكس_وتيلس_برينت_ينف_فاريابليس` | `behavex.utils.print_env_variables` | دالة |
| `بيهافيكس_وتيلس_تري_وبيرات_ديسكريبتور` | `behavex.utils.try_operate_descriptor` | دالة |
| `بيهافيكس_وتيلس_تضمين_اسم_طابق` | `behavex.utils.IncludeNameMatch` | دالة |
| `بيهافيكس_وتيلس_تضمين_اسم_طابق_طابق` | `behavex.utils.IncludeNameMatch.match` | دالة |
| `بيهافيكس_وتيلس_تضمين_اسم_طابق_منطقي` | `behavex.utils.IncludeNameMatch.bool` | دالة |
| `بيهافيكس_وتيلس_تضمين_باثس_طابق` | `behavex.utils.IncludePathsMatch` | دالة |
| `بيهافيكس_وتيلس_تضمين_باثس_طابق_طابق` | `behavex.utils.IncludePathsMatch.match` | دالة |
| `بيهافيكس_وتيلس_تضمين_باثس_طابق_منطقي` | `behavex.utils.IncludePathsMatch.bool` | دالة |
| `بيهافيكس_وتيلس_جلب_اسم_فيلتيرس` | `behavex.utils.get_name_filters` | دالة |
| `بيهافيكس_وتيلس_جلب_اوتوريتري_محاولات` | `behavex.utils.get_autoretry_attempts` | دالة |
| `بيهافيكس_وتيلس_جلب_تسجيل_ليفيل` | `behavex.utils.get_logging_level` | دالة |
| `بيهافيكس_وتيلس_جلب_جسون_ريسولتس` | `behavex.utils.get_json_results` | دالة |
| `بيهافيكس_وتيلس_جلب_سيناريو_تاجس` | `behavex.utils.get_scenario_tags` | دالة |
| `بيهافيكس_وتيلس_جلب_سيناريو_وردير` | `behavex.utils.get_scenario_order` | دالة |
| `بيهافيكس_وتيلس_جلب_سيناريوس_ينستانسيس` | `behavex.utils.get_scenarios_instances` | دالة |
| `بيهافيكس_وتيلس_جلب_فيتور_اند_سيناريو_سطر` | `behavex.utils.get_feature_and_scenario_line` | دالة |
| `بيهافيكس_وتيلس_جلب_فيتور_وردير` | `behavex.utils.get_feature_order` | دالة |
| `بيهافيكس_وتيلس_جلب_كل_فيتور_سيناريوس` | `behavex.utils.get_all_feature_scenarios` | دالة |
| `بيهافيكس_وتيلس_جلب_نص` | `behavex.utils.get_text` | دالة |
| `بيهافيكس_وتيلس_جينيرات_ريبورتس` | `behavex.utils.generate_reports` | دالة |
| `بيهافيكس_وتيلس_جينيرات_هاش` | `behavex.utils.generate_hash` | دالة |
| `بيهافيكس_وتيلس_جينيرات_ويد` | `behavex.utils.generate_uuid` | دالة |
| `بيهافيكس_وتيلس_شاولد_فيتور_بي_شغّل` | `behavex.utils.should_feature_be_run` | دالة |
| `بيهافيكس_وتيلس_ضبط_بيهاف_تاجس` | `behavex.utils.set_behave_tags` | دالة |
| `بيهافيكس_وتيلس_ضبط_بيهاف_تاجس_ليجاسي` | `behavex.utils.set_behave_tags_legacy` | دالة |
| `بيهافيكس_وتيلس_ضبط_سيستيم_باثس` | `behavex.utils.set_system_paths` | دالة |
| `بيهافيكس_وتيلس_ضبط_ينف_فاريابل` | `behavex.utils.set_env_variable` | دالة |
| `بيهافيكس_وتيلس_ضبط_ينفيرون_إعداد` | `behavex.utils.set_environ_config` | دالة |
| `بيهافيكس_وتيلس_طابق_أي_اسم` | `behavex.utils.match_any_name` | دالة |
| `بيهافيكس_وتيلس_طابق_أي_باثس` | `behavex.utils.match_any_paths` | دالة |
| `بيهافيكس_وتيلس_طابق_تضمين` | `behavex.utils.MatchInclude` | دالة |
| `بيهافيكس_وتيلس_طابق_تضمين_طابق` | `behavex.utils.MatchInclude.match` | دالة |
| `بيهافيكس_وتيلس_طابق_تضمين_منطقي` | `behavex.utils.MatchInclude.bool` | دالة |
| `بيهافيكس_وتيلس_طول_سيناريوس` | `behavex.utils.len_scenarios` | دالة |
| `بيهافيكس_وتيلس_كلينوب_فولديرس` | `behavex.utils.cleanup_folders` | دالة |
| `بيهافيكس_وتيلس_كونفيجور_تسجيل` | `behavex.utils.configure_logging` | دالة |
| `بيهافيكس_وتيلس_هاندل_يكسيكوتيون_كومبليت_رد_نداء` | `behavex.utils.handle_execution_complete_callback` | دالة |
| `بيهافيكس_وتيلس_يكسباند_باثس` | `behavex.utils.expand_paths` | دالة |
| `بيهافيكس_وتيلس_يكسبلور_فيتوريس` | `behavex.utils.explore_features` | دالة |
| `بيهافيكس_وتيلس_يكستراكت_وردير_فروم_تاجس` | `behavex.utils.extract_order_from_tags` | دالة |
| `بيهافيكس_وتيلس_يملك_سيناريو_سطر_رقم` | `behavex.utils.has_scenario_line_number` | دالة |
| `بيهافيكس_يكسيكوتيون_سينجليتون_يكسيكوتيون_سينجليتون` | `behavex.execution_singleton.ExecutionSingleton` | دالة |
| `بيهافيكس_ينفيرونمينت_باتش_سيناريو_ويث_اوتوريتري` | `behavex.environment.patch_scenario_with_autoretry` | دالة |
| `بيهافيكس_ينفيرونمينت_بعد_تاج` | `behavex.environment.after_tag` | دالة |
| `بيهافيكس_ينفيرونمينت_بعد_ستيب` | `behavex.environment.after_step` | دالة |
| `بيهافيكس_ينفيرونمينت_بعد_فيتور` | `behavex.environment.after_feature` | دالة |
| `بيهافيكس_ينفيرونمينت_بعد_كل` | `behavex.environment.after_all` | دالة |
| `بيهافيكس_ينفيرونمينت_قبل_تاج` | `behavex.environment.before_tag` | دالة |
| `بيهافيكس_ينفيرونمينت_قبل_ستيب` | `behavex.environment.before_step` | دالة |
| `بيهافيكس_ينفيرونمينت_قبل_سيناريو` | `behavex.environment.before_scenario` | دالة |
| `بيهافيكس_ينفيرونمينت_قبل_فيتور` | `behavex.environment.before_feature` | دالة |
| `بيهافيكس_ينفيرونمينت_قبل_كل` | `behavex.environment.before_all` | دالة |
| `بيهافيكس_ينفيرونمينت_مدّد_بيهاف_هوكس` | `behavex.environment.extend_behave_hooks` | دالة |
| `بيهافيكس_اوتبوتس_فورماتير_ماناجير_افتراضي_فورماتير_DIR` | `behavex.outputs.formatter_manager.DEFAULT_FORMATTER_DIR` | ثابت |
| `بيهافيكس_رونير_EXIT_ERROR` | `behavex.runner.EXIT_ERROR` | ثابت |
| `بيهافيكس_رونير_EXIT_OK` | `behavex.runner.EXIT_OK` | ثابت |
| `بيهافيكس_رونير_افتراضي_فورماتير_DIR` | `behavex.runner.DEFAULT_FORMATTER_DIR` | ثابت |
| `بيهافيكس_رونير_يكسيكوتيون_بلوكيد_MSG` | `behavex.runner.EXECUTION_BLOCKED_MSG` | ثابت |
| `بيهافيكس_وتيلس_منقضي_START_TIME` | `behavex.utils.ELAPSED_START_TIME` | ثابت |
