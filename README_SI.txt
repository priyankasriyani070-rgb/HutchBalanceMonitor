Hutch Balance Monitor — Android starter project

මෙය Android Studio project source එකකි. මෙය දැනට install කළ හැකි APK එකක් නොවේ.

දැනට ක්‍රියාකරන දේ:
- Data සහ cash balance අතින් ඇතුළත් කිරීම.
- ඇතුළත් කළ අගයන් Android notification එකේ පෙන්වීම.
- USSD (*344#) dialer එක විවෘත කිරීම; පරිශීලකයාම request එක තහවුරු කරයි.
- BAL SMS එක 344 වෙත යැවීමට SMS app එක සූදානම් කිරීම; පරිශීලකයාම Send ඔබයි.

තවම නොමැති දේ:
- Hutch USSD response ස්වයංක්‍රීයව කියවීම.
- Hutch SMS ස්වයංක්‍රීයව යැවීම/කියවීම.
- විනාඩි 5කට වරක් සැබෑ balance auto-update කිරීම.

හේතුව:
Hutch විසින් third-party app එකකට භාවිතා කළ හැකි නිල API/response protocol එකක් තහවුරු කර නැත. Android හි background scheduling සහ SMS/USSD අවසර සීමා ද ඇත. ඒ නිසා දැනට ව්‍යාජ balance හෝ වැඩ කරන බවට බොරු auto-update එකක් නොදක්වයි.

Build:
1. Android Studio ස්ථාපනය කරන්න.
2. මෙම ZIP එක extract කරන්න.
3. Android Studio > Open > HutchBalanceMonitor folder එක තෝරන්න.
4. Gradle sync සම්පූර්ණ වූ පසු Run ඔබන්න.
5. Android 13 notification permission එක Allow කරන්න.

Package: com.example.hutchbalancemonitor
Min Android: 8.0 (API 26)
Target SDK: 35
