Last updated: 2026-12-10

# مكتبة formulaic للغة APL

مكتبة formulaic للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `formulaic`.

## التثبيت

```
عمار مكتبة تحميل formulaic
```

أو من داخل مشروعك:

```apl
استورد formulaic
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `formulaic`، فلازم تكون متسطبة:

```
pip install formulaic
```

## الكلمات اللي بتضيفها

**222 عنصراً عربياً** (الدوال: 202، الثوابت: 20).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فورموليك_بارسير_أنواع_است_نود_AST_نود` | `formulaic.parser.types.ast_node.ASTNode` | دالة |
| `فورموليك_بارسير_أنواع_است_نود_AST_نود_إلى_تيرمس` | `formulaic.parser.types.ast_node.ASTNode.to_terms` | دالة |
| `فورموليك_بارسير_أنواع_است_نود_AST_نود_سطّح` | `formulaic.parser.types.ast_node.ASTNode.flatten` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين` | `formulaic.parser.types.token.Token` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_إلى_تيرمس` | `formulaic.parser.types.token.Token.to_terms` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_إلى_عامل` | `formulaic.parser.types.token.Token.to_factor` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_انسخ_ويث_اترس` | `formulaic.parser.types.token.Token.copy_with_attrs` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_جلب_ساورك_كونتيكست` | `formulaic.parser.types.token.Token.get_source_context` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_حدّث` | `formulaic.parser.types.token.Token.update` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_سطّح` | `formulaic.parser.types.token.Token.flatten` | دالة |
| `فورموليك_بارسير_أنواع_توكين_توكين_قسّم` | `formulaic.parser.types.token.Token.split` | دالة |
| `فورموليك_بارسير_أنواع_تيرم_تيرم` | `formulaic.parser.types.term.Term` | دالة |
| `فورموليك_بارسير_أنواع_تيرم_تيرم_إلى_تيرمس` | `formulaic.parser.types.term.Term.to_terms` | دالة |
| `فورموليك_بارسير_أنواع_عامل_عامل` | `formulaic.parser.types.factor.Factor` | دالة |
| `فورموليك_بارسير_أنواع_عامل_عامل_إلى_تيرمس` | `formulaic.parser.types.factor.Factor.to_terms` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير` | `formulaic.parser.types.formula_parser.FormulaParser` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_بارس` | `formulaic.parser.types.formula_parser.FormulaParser.parse` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_است` | `formulaic.parser.types.formula_parser.FormulaParser.get_ast` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_است_فروم_توكينس` | `formulaic.parser.types.formula_parser.FormulaParser.get_ast_from_tokens` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_توكينس` | `formulaic.parser.types.formula_parser.FormulaParser.get_tokens` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_توكينس_فروم_فورمولا` | `formulaic.parser.types.formula_parser.FormulaParser.get_tokens_from_formula` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_تيرمس` | `formulaic.parser.types.formula_parser.FormulaParser.get_terms` | دالة |
| `فورموليك_بارسير_أنواع_فورمولا_بارسير_فورمولا_بارسير_جلب_تيرمس_فروم_است` | `formulaic.parser.types.formula_parser.FormulaParser.get_terms_from_ast` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_ريسولفير_وبيراتور_ريسولفير` | `formulaic.parser.types.operator_resolver.OperatorResolver` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_ريسولفير_وبيراتور_ريسولفير_ريسولف` | `formulaic.parser.types.operator_resolver.OperatorResolver.resolve` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_ريسولفير_وبيراتور_ريسولفير_وبيراتور_تابل` | `formulaic.parser.types.operator_resolver.OperatorResolver.operator_table` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_وبيراتور` | `formulaic.parser.types.operator.Operator` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_وبيراتور_إلى_تيرمس` | `formulaic.parser.types.operator.Operator.to_terms` | دالة |
| `فورموليك_بارسير_أنواع_وبيراتور_وبيراتور_اكسيبتس_كونتيكست` | `formulaic.parser.types.operator.Operator.accepts_context` | دالة |
| `فورموليك_بارسير_أنواع_ورديريد_ضبط_ورديريد_ضبط` | `formulaic.parser.types.ordered_set.OrderedSet` | دالة |
| `فورموليك_بارسير_الجوس_سانيتيز_توكينس_سانيتيز_بيثون_كود` | `formulaic.parser.algos.sanitize_tokens.sanitize_python_code` | دالة |
| `فورموليك_بارسير_الجوس_سانيتيز_توكينس_سانيتيز_توكينس` | `formulaic.parser.algos.sanitize_tokens.sanitize_tokens` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_فورمولا_بارسير` | `formulaic.parser.parser.DefaultFormulaParser` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_فورمولا_بارسير_جلب_توكينس_فروم_فورمولا` | `formulaic.parser.parser.DefaultFormulaParser.get_tokens_from_formula` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_فورمولا_بارسير_جلب_تيرمس_فروم_است` | `formulaic.parser.parser.DefaultFormulaParser.get_terms_from_ast` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_فورمولا_بارسير_ضبط_فيتور_أعلام` | `formulaic.parser.parser.DefaultFormulaParser.set_feature_flags` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_وبيراتور_ريسولفير` | `formulaic.parser.parser.DefaultOperatorResolver` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_وبيراتور_ريسولفير_ريسولف` | `formulaic.parser.parser.DefaultOperatorResolver.resolve` | دالة |
| `فورموليك_بارسير_بارسير_افتراضي_وبيراتور_ريسولفير_ضبط_فيتور_أعلام` | `formulaic.parser.parser.DefaultOperatorResolver.set_feature_flags` | دالة |
| `فورموليك_بارسير_وتيلس_أدرج_توكينس_بعد` | `formulaic.parser.utils.insert_tokens_after` | دالة |
| `فورموليك_بارسير_وتيلس_ريبلاك_توكينس` | `formulaic.parser.utils.replace_tokens` | دالة |
| `فورموليك_بارسير_وتيلس_ميرج_وبيراتور_توكينس` | `formulaic.parser.utils.merge_operator_tokens` | دالة |
| `فورموليك_بارسير_وتيلس_يكسك_فور_توكين` | `formulaic.parser.utils.exc_for_token` | دالة |
| `فورموليك_بارسير_وتيلس_يكسك_فور_ميسينج_وبيراتور` | `formulaic.parser.utils.exc_for_missing_operator` | دالة |
| `فورموليك_ترانسفورمس_باتسي_كومبات_Q` | `formulaic.transforms.patsy_compat.Q` | دالة |
| `فورموليك_ترانسفورمس_باتسي_كومبات_تريتمينت` | `formulaic.transforms.patsy_compat.Treatment` | دالة |
| `فورموليك_ترانسفورمس_باتسي_كومبات_ستاندارديز` | `formulaic.transforms.patsy_compat.standardize` | دالة |
| `فورموليك_ترانسفورمس_كوبيك_سبلين_بارس_باوندس` | `formulaic.transforms.cubic_spline.parse_bounds` | دالة |
| `فورموليك_ترانسفورمس_كوبيك_سبلين_كوبيك_سبلين` | `formulaic.transforms.cubic_spline.cubic_spline` | دالة |
| `فورموليك_ترانسفورمس_كوبيك_سبلين_يكسترابولاتيون_خطأ` | `formulaic.transforms.cubic_spline.ExtrapolationError` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_C` | `formulaic.transforms.contrasts.C` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_SAS_كونتراستس` | `formulaic.transforms.contrasts.SASContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_SAS_كونتراستس_جلب_أسقط_فيلد` | `formulaic.transforms.contrasts.SASContrasts.get_drop_field` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_بولي_كونتراستس` | `formulaic.transforms.contrasts.PolyContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_بولي_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.PolyContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_بولي_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.PolyContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_تريتمينت_كونتراستس` | `formulaic.transforms.contrasts.TreatmentContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_تريتمينت_كونتراستس_جلب_أسقط_فيلد` | `formulaic.transforms.contrasts.TreatmentContrasts.get_drop_field` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_تريتمينت_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.TreatmentContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_تريتمينت_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.TreatmentContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_ديف_كونتراستس` | `formulaic.transforms.contrasts.DiffContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_ديف_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.DiffContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_ديف_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.DiffContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كوستوم_كونتراستس` | `formulaic.transforms.contrasts.CustomContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كوستوم_كونتراستس_جلب_أسقط_فيلد` | `formulaic.transforms.contrasts.CustomContrasts.get_drop_field` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كوستوم_كونتراستس_جلب_سبانس_ينتيرسيبت` | `formulaic.transforms.contrasts.CustomContrasts.get_spans_intercept` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كوستوم_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.CustomContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كوستوم_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.CustomContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس` | `formulaic.transforms.contrasts.Contrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_ابلي` | `formulaic.transforms.contrasts.Contrasts.apply` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_أسقط_فيلد` | `formulaic.transforms.contrasts.Contrasts.get_drop_field` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_سبانس_ينتيرسيبت` | `formulaic.transforms.contrasts.Contrasts.get_spans_intercept` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_عامل_فورمات` | `formulaic.transforms.contrasts.Contrasts.get_factor_format` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.Contrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_كودينج_ماتريكس` | `formulaic.transforms.contrasts.Contrasts.get_coding_matrix` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.Contrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_جلب_كويفيسينت_ماتريكس` | `formulaic.transforms.contrasts.Contrasts.get_coefficient_matrix` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_حالة` | `formulaic.transforms.contrasts.ContrastsState` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_حالة_جلب_كودينج_ماتريكس` | `formulaic.transforms.contrasts.ContrastsState.get_coding_matrix` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_حالة_جلب_كويفيسينت_ماتريكس` | `formulaic.transforms.contrasts.ContrastsState.get_coefficient_matrix` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_ريجيستري` | `formulaic.transforms.contrasts.ContrastsRegistry` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_مجموع_كونتراستس` | `formulaic.transforms.contrasts.SumContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_مجموع_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.SumContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_مجموع_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.SumContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_هيلميرت_كونتراستس` | `formulaic.transforms.contrasts.HelmertContrasts` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_هيلميرت_كونتراستس_جلب_كودينج_كولومن_ناميس` | `formulaic.transforms.contrasts.HelmertContrasts.get_coding_column_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_هيلميرت_كونتراستس_جلب_كويفيسينت_رو_ناميس` | `formulaic.transforms.contrasts.HelmertContrasts.get_coefficient_row_names` | دالة |
| `فورموليك_ترانسفورمس_كونتراستس_ينكود_كونتراستس` | `formulaic.transforms.contrasts.encode_contrasts` | دالة |
| `فورموليك_سوجار_موديل_ماتريكس` | `formulaic.sugar.model_matrix` | دالة |
| `فورموليك_فورمولا_ستروكتوريد_فورمولا` | `formulaic.formula.StructuredFormula` | دالة |
| `فورموليك_فورمولا_ستروكتوريد_فورمولا_جلب_موديل_ماتريكس` | `formulaic.formula.StructuredFormula.get_model_matrix` | دالة |
| `فورموليك_فورمولا_ستروكتوريد_فورمولا_ديفيرينتيات` | `formulaic.formula.StructuredFormula.differentiate` | دالة |
| `فورموليك_فورمولا_سيمبل_فورمولا` | `formulaic.formula.SimpleFormula` | دالة |
| `فورموليك_فورمولا_سيمبل_فورمولا_أدرج` | `formulaic.formula.SimpleFormula.insert` | دالة |
| `فورموليك_فورمولا_سيمبل_فورمولا_جلب_موديل_ماتريكس` | `formulaic.formula.SimpleFormula.get_model_matrix` | دالة |
| `فورموليك_فورمولا_سيمبل_فورمولا_ديفيرينتيات` | `formulaic.formula.SimpleFormula.differentiate` | دالة |
| `فورموليك_فورمولا_فورمولا` | `formulaic.formula.Formula` | دالة |
| `فورموليك_فورمولا_فورمولا_جلب_موديل_ماتريكس` | `formulaic.formula.Formula.get_model_matrix` | دالة |
| `فورموليك_فورمولا_فورمولا_ديفيرينتيات` | `formulaic.formula.Formula.differentiate` | دالة |
| `فورموليك_فورمولا_ورديرينج_ميثود` | `formulaic.formula.OrderingMethod` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير` | `formulaic.materializers.base.FormulaMaterializer` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_جلب_موديل_ماتريكس` | `formulaic.materializers.base.FormulaMaterializer.get_model_matrix` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_سوبورتس_INPUT` | `formulaic.materializers.base.FormulaMaterializer.SUPPORTS_INPUT` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_ميتا` | `formulaic.materializers.base.FormulaMaterializerMeta` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_ميتا_فور_بيانات` | `formulaic.materializers.base.FormulaMaterializerMeta.for_data` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_ميتا_فور_ماتيرياليزير` | `formulaic.materializers.base.FormulaMaterializerMeta.for_materializer` | دالة |
| `فورموليك_ماتيرياليزيرس_أساس_ينكوديد_تيرم_ستروكتور` | `formulaic.materializers.base.EncodedTermStructure` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_سكوبيد_تيرم_سكوبيد_تيرم` | `formulaic.materializers.types.scoped_term.ScopedTerm` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_سكوبيد_تيرم_سكوبيد_تيرم_انسخ` | `formulaic.materializers.types.scoped_term.ScopedTerm.copy` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_سكوبيد_تيرم_سكوبيد_تيرم_ريهيدرات` | `formulaic.materializers.types.scoped_term.ScopedTerm.rehydrate` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_سكوبيد_عامل_سكوبيد_عامل` | `formulaic.materializers.types.scoped_factor.ScopedFactor` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_عامل_قيم_عامل_قيم` | `formulaic.materializers.types.factor_values.FactorValues` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_عامل_قيم_عامل_قيم_ميتاداتا` | `formulaic.materializers.types.factor_values.FactorValuesMetadata` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_عامل_قيم_عامل_قيم_ميتاداتا_جلب_فورمات` | `formulaic.materializers.types.factor_values.FactorValuesMetadata.get_format` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_عامل_قيم_عامل_قيم_ميتاداتا_ريبلاك` | `formulaic.materializers.types.factor_values.FactorValuesMetadata.replace` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_يفالواتيد_عامل_يفالواتيد_عامل` | `formulaic.materializers.types.evaluated_factor.EvaluatedFactor` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_يفالواتيد_عامل_يفالواتيد_عامل_ريبلاك` | `formulaic.materializers.types.evaluated_factor.EvaluatedFactor.replace` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_ينومس_NA_اكتيون` | `formulaic.materializers.types.enums.NAAction` | دالة |
| `فورموليك_ماتيرياليزيرس_أنواع_ينومس_كلوستير_حسب` | `formulaic.materializers.types.enums.ClusterBy` | دالة |
| `فورموليك_ماتيرياليزيرس_بانداس_بانداس_ماتيرياليزير` | `formulaic.materializers.pandas.PandasMaterializer` | دالة |
| `فورموليك_ماتيرياليزيرس_ناروهالس_ناروهالس_ماتيرياليزير` | `formulaic.materializers.narwhals.NarwhalsMaterializer` | دالة |
| `فورموليك_ماتيرياليزيرس_ناروهالس_ناروهالس_ماتيرياليزير_سوبورتس_INPUT` | `formulaic.materializers.narwhals.NarwhalsMaterializer.SUPPORTS_INPUT` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك` | `formulaic.model_spec.ModelSpec` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_تيرم_سليسيس` | `formulaic.model_spec.ModelSpec.term_slices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_تيرم_فاريابليس` | `formulaic.model_spec.ModelSpec.term_variables` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_تيرم_فاكتورس` | `formulaic.model_spec.ModelSpec.term_factors` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_تيرم_ينديسيس` | `formulaic.model_spec.ModelSpec.term_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_تيرم_ينديسيس` | `formulaic.model_spec.ModelSpec.get_term_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_شريحة` | `formulaic.model_spec.ModelSpec.get_slice` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_فاريابل_ينديسيس` | `formulaic.model_spec.ModelSpec.get_variable_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_كولومن_ينديسيس` | `formulaic.model_spec.ModelSpec.get_column_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_لينير_كونسترينتس` | `formulaic.model_spec.ModelSpec.get_linear_constraints` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_ماتيرياليزير` | `formulaic.model_spec.ModelSpec.get_materializer` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_جلب_موديل_ماتريكس` | `formulaic.model_spec.ModelSpec.get_model_matrix` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_حدّث` | `formulaic.model_spec.ModelSpec.update` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_ديفيرينتيات` | `formulaic.model_spec.ModelSpec.differentiate` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_سوبسيت` | `formulaic.model_spec.ModelSpec.subset` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_عامل_تيرمس` | `formulaic.model_spec.ModelSpec.factor_terms` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_عامل_فاريابليس` | `formulaic.model_spec.ModelSpec.factor_variables` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_عامل_كونتراستس` | `formulaic.model_spec.ModelSpec.factor_contrasts` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فاريابل_تيرمس` | `formulaic.model_spec.ModelSpec.variable_terms` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فاريابل_ينديسيس` | `formulaic.model_spec.ModelSpec.variable_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فاريابليس` | `formulaic.model_spec.ModelSpec.variables` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فاريابليس_حسب_ساورك` | `formulaic.model_spec.ModelSpec.variables_by_source` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فاكتورس` | `formulaic.model_spec.ModelSpec.factors` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_فروم_سبيك` | `formulaic.model_spec.ModelSpec.from_spec` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_كولومن_ناميس` | `formulaic.model_spec.ModelSpec.column_names` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيك_كولومن_ينديسيس` | `formulaic.model_spec.ModelSpec.column_indices` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيكس` | `formulaic.model_spec.ModelSpecs` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيكس_جلب_موديل_ماتريكس` | `formulaic.model_spec.ModelSpecs.get_model_matrix` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيكس_ديفيرينتيات` | `formulaic.model_spec.ModelSpecs.differentiate` | دالة |
| `فورموليك_موديل_سبيك_موديل_سبيكس_سوبسيت` | `formulaic.model_spec.ModelSpecs.subset` | دالة |
| `فورموليك_وتيلس_ديبريكاتيونس_ديبريكاتيد` | `formulaic.utils.deprecations.deprecated` | دالة |
| `فورموليك_وتيلس_سبارس_كاتيجوريكال_ينكود_سيريس_إلى_سبارس_كسك_ماتريكس` | `formulaic.utils.sparse.categorical_encode_series_to_sparse_csc_matrix` | دالة |
| `فورموليك_وتيلس_ستاتيفول_ترانسفورمس_ستاتيفول_ترانسفورم` | `formulaic.utils.stateful_transforms.stateful_transform` | دالة |
| `فورموليك_وتيلس_ستاتيفول_ترانسفورمس_ستاتيفول_يفال` | `formulaic.utils.stateful_transforms.stateful_eval` | دالة |
| `فورموليك_وتيلس_ستروكتوريد_ستروكتوريد` | `formulaic.utils.structured.Structured` | دالة |
| `فورموليك_وتيلس_سينتينيلس_سينتينيل` | `formulaic.utils.sentinels.Sentinel` | دالة |
| `فورموليك_وتيلس_فاريابليس_جلب_ريكويريد_فاريابليس` | `formulaic.utils.variables.get_required_variables` | دالة |
| `فورموليك_وتيلس_فاريابليس_جلب_يكسبريسيون_فاريابليس` | `formulaic.utils.variables.get_expression_variables` | دالة |
| `فورموليك_وتيلس_فاريابليس_فاريابل` | `formulaic.utils.variables.Variable` | دالة |
| `فورموليك_وتيلس_فاريابليس_فاريابل_اتحاد` | `formulaic.utils.variables.Variable.union` | دالة |
| `فورموليك_وتيلس_كاست_اس_كولومنس` | `formulaic.utils.cast.as_columns` | دالة |
| `فورموليك_وتيلس_كاست_بروباجات_ميتاداتا` | `formulaic.utils.cast.propagate_metadata` | دالة |
| `فورموليك_وتيلس_كالكولوس_ديفيرينتيات_تيرم` | `formulaic.utils.calculus.differentiate_term` | دالة |
| `فورموليك_وتيلس_كود_سانيتيز_فاريابل_اسم` | `formulaic.utils.code.sanitize_variable_name` | دالة |
| `فورموليك_وتيلس_كود_سانيتيز_فاريابل_ناميس` | `formulaic.utils.code.sanitize_variable_names` | دالة |
| `فورموليك_وتيلس_كود_فورمات_يكسبر` | `formulaic.utils.code.format_expr` | دالة |
| `فورموليك_وتيلس_كونتيكست_كابتور_كونتيكست` | `formulaic.utils.context.capture_context` | دالة |
| `فورموليك_وتيلس_كونسترينتس_سكاليد_عامل` | `formulaic.utils.constraints.ScaledFactor` | دالة |
| `فورموليك_وتيلس_كونسترينتس_كونسترينت_توكين` | `formulaic.utils.constraints.ConstraintToken` | دالة |
| `فورموليك_وتيلس_كونسترينتس_كونسترينت_توكين_إلى_تيرمس` | `formulaic.utils.constraints.ConstraintToken.to_terms` | دالة |
| `فورموليك_وتيلس_كونسترينتس_كونسترينت_توكين_فور_توكين` | `formulaic.utils.constraints.ConstraintToken.for_token` | دالة |
| `فورموليك_وتيلس_كونسترينتس_كونسترينت_وبيراتور_ريسولفير` | `formulaic.utils.constraints.ConstraintOperatorResolver` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينت_بارسير` | `formulaic.utils.constraints.LinearConstraintParser` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينت_بارسير_جلب_است` | `formulaic.utils.constraints.LinearConstraintParser.get_ast` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينت_بارسير_جلب_توكينس` | `formulaic.utils.constraints.LinearConstraintParser.get_tokens` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينت_بارسير_جلب_تيرمس` | `formulaic.utils.constraints.LinearConstraintParser.get_terms` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينت_بارسير_جلب_ماتريكس` | `formulaic.utils.constraints.LinearConstraintParser.get_matrix` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينتس` | `formulaic.utils.constraints.LinearConstraints` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينتس_شو` | `formulaic.utils.constraints.LinearConstraints.show` | دالة |
| `فورموليك_وتيلس_كونسترينتس_لينير_كونسترينتس_فروم_سبيك` | `formulaic.utils.constraints.LinearConstraints.from_spec` | دالة |
| `فورموليك_وتيلس_ليريد_مابينج_ليريد_مابينج` | `formulaic.utils.layered_mapping.LayeredMapping` | دالة |
| `فورموليك_وتيلس_ليريد_مابينج_ليريد_مابينج_جلب_لير_اسم_فور_مفتاح` | `formulaic.utils.layered_mapping.LayeredMapping.get_layer_name_for_key` | دالة |
| `فورموليك_وتيلس_ليريد_مابينج_ليريد_مابينج_جلب_ويث_لير_اسم` | `formulaic.utils.layered_mapping.LayeredMapping.get_with_layer_name` | دالة |
| `فورموليك_وتيلس_ليريد_مابينج_ليريد_مابينج_ناميد_ليرس` | `formulaic.utils.layered_mapping.LayeredMapping.named_layers` | دالة |
| `فورموليك_وتيلس_ليريد_مابينج_ليريد_مابينج_ويث_ليرس` | `formulaic.utils.layered_mapping.LayeredMapping.with_layers` | دالة |
| `فورموليك_وتيلس_نول_هاندلينج_أسقط_روس` | `formulaic.utils.null_handling.drop_rows` | دالة |
| `فورموليك_وتيلس_نول_هاندلينج_جد_نولس` | `formulaic.utils.null_handling.find_nulls` | دالة |
| `فورموليك_وتيلس_يتيراتورس_قابل_للاطلاع_تكرار` | `formulaic.utils.iterators.peekable_iter` | دالة |
| `فورموليك_وتيلس_يتيراتورس_قابل_للاطلاع_تكرار_اطّلع` | `formulaic.utils.iterators.peekable_iter.peek` | دالة |
| `فورموليك_يرورس_بيانات_ميسماتش_وارنينج` | `formulaic.errors.DataMismatchWarning` | دالة |
| `فورموليك_يرورس_عامل_يفالواتيون_خطأ` | `formulaic.errors.FactorEvaluationError` | دالة |
| `فورموليك_يرورس_عامل_ينكودينج_خطأ` | `formulaic.errors.FactorEncodingError` | دالة |
| `فورموليك_يرورس_فورمولا_بارسينج_خطأ` | `formulaic.errors.FormulaParsingError` | دالة |
| `فورموليك_يرورس_فورمولا_سينتاكس_خطأ` | `formulaic.errors.FormulaSyntaxError` | دالة |
| `فورموليك_يرورس_فورمولا_ماتيرياليزاتيون_خطأ` | `formulaic.errors.FormulaMaterializationError` | دالة |
| `فورموليك_يرورس_فورمولا_ماتيرياليزير_نوت_فاوند_خطأ` | `formulaic.errors.FormulaMaterializerNotFoundError` | دالة |
| `فورموليك_يرورس_فورمولا_ماتيرياليزير_ينفاليد_خطأ` | `formulaic.errors.FormulaMaterializerInvalidError` | دالة |
| `فورموليك_يرورس_فورمولا_ينفاليد_خطأ` | `formulaic.errors.FormulaInvalidError` | دالة |
| `فورموليك_يرورس_فورموليك_خطأ` | `formulaic.errors.FormulaicError` | دالة |
| `فورموليك_يرورس_فورموليك_وارنينج` | `formulaic.errors.FormulaicWarning` | دالة |
| `فورموليك_بارسير_أنواع_تيرم_TYPE_تشيكينج` | `formulaic.parser.types.term.TYPE_CHECKING` | ثابت |
| `فورموليك_بارسير_أنواع_عامل_TYPE_تشيكينج` | `formulaic.parser.types.factor.TYPE_CHECKING` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_TYPE_تشيكينج` | `formulaic.transforms.contrasts.TYPE_CHECKING` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_تريتمينت_كونتراستس_عامل_فورمات_ريدوسيد` | `formulaic.transforms.contrasts.TreatmentContrasts.FACTOR_FORMAT_REDUCED` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_ديف_كونتراستس_عامل_فورمات_ريدوسيد` | `formulaic.transforms.contrasts.DiffContrasts.FACTOR_FORMAT_REDUCED` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_عامل_فورمات` | `formulaic.transforms.contrasts.Contrasts.FACTOR_FORMAT` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_عامل_فورمات_ريدوسيد` | `formulaic.transforms.contrasts.Contrasts.FACTOR_FORMAT_REDUCED` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_كونتراستس_ينتيرفاك_RAISE_ON_فيولاتيون` | `formulaic.transforms.contrasts.Contrasts.INTERFACE_RAISE_ON_VIOLATION` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_مجموع_كونتراستس_عامل_فورمات_ريدوسيد` | `formulaic.transforms.contrasts.SumContrasts.FACTOR_FORMAT_REDUCED` | ثابت |
| `فورموليك_ترانسفورمس_كونتراستس_هيلميرت_كونتراستس_عامل_فورمات_ريدوسيد` | `formulaic.transforms.contrasts.HelmertContrasts.FACTOR_FORMAT_REDUCED` | ثابت |
| `فورموليك_ماتيرياليزيرس_أساس_TYPE_تشيكينج` | `formulaic.materializers.base.TYPE_CHECKING` | ثابت |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_ريجيستير_بريسيدينك` | `formulaic.materializers.base.FormulaMaterializer.REGISTER_PRECEDENCE` | ثابت |
| `فورموليك_ماتيرياليزيرس_أساس_فورمولا_ماتيرياليزير_ميتا_ينتيرفاك_RAISE_ON_فيولاتيون` | `formulaic.materializers.base.FormulaMaterializerMeta.INTERFACE_RAISE_ON_VIOLATION` | ثابت |
| `فورموليك_ماتيرياليزيرس_أنواع_عامل_قيم_TYPE_تشيكينج` | `formulaic.materializers.types.factor_values.TYPE_CHECKING` | ثابت |
| `فورموليك_ماتيرياليزيرس_بانداس_TYPE_تشيكينج` | `formulaic.materializers.pandas.TYPE_CHECKING` | ثابت |
| `فورموليك_ماتيرياليزيرس_بانداس_بانداس_ماتيرياليزير_ريجيستير_NAME` | `formulaic.materializers.pandas.PandasMaterializer.REGISTER_NAME` | ثابت |
| `فورموليك_ماتيرياليزيرس_ناروهالس_TYPE_تشيكينج` | `formulaic.materializers.narwhals.TYPE_CHECKING` | ثابت |
| `فورموليك_ماتيرياليزيرس_ناروهالس_ناروهالس_ماتيرياليزير_ريجيستير_NAME` | `formulaic.materializers.narwhals.NarwhalsMaterializer.REGISTER_NAME` | ثابت |
| `فورموليك_موديل_سبيك_TYPE_تشيكينج` | `formulaic.model_spec.TYPE_CHECKING` | ثابت |
| `فورموليك_وتيلس_ستاتيفول_ترانسفورمس_TYPE_تشيكينج` | `formulaic.utils.stateful_transforms.TYPE_CHECKING` | ثابت |
