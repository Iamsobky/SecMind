# SOC AI Triage Lab

مشروع SOC مصغّر على AWS باستخدام Wazuh، مع طبقة AI (Gemini) بتحلل التنبيهات الخطيرة وتشرحها بالعربي، وتبعتها على Telegram.

## المحتوى
- `integrations/custom-ai-triage`: سكريبت تكامل Gemini مع Wazuh (تحليل، ربط أحداث، إعادة محاولة).
- `rules/local_rules.xml`: القواعد المخصصة (كشف ملفات خبيثة، SQL Injection، تكامل AI).

## ملاحظة أمان
السكريبت بيقرا المفاتيح والـ Tokens من ملفات منفصلة خارج هذا الريبو (`.ai_key`, `.tg_token`, `.tg_chat_id`)، ومفيش أي سر مكتوب هنا مباشرة.

## السيناريوهات المدعومة
1. كشف ملف خبيث (VirusTotal) ومسح تلقائي.
2. كشف IP خبيث (AlienVault) وحظر تلقائي.
3. كشف SSH Brute Force وحظر تلقائي.
4. كشف SQL Injection بقاعدة مخصصة.

كل تنبيه خطورته 10 فأعلى بيتحلل بالـ AI ويظهر في Wazuh Dashboard وعلى Telegram.
