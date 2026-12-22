# FACTORY BUILDER — کارخانه‌ساز

> **Play / اجرا:** Open [`factory_builder_v1.html`](factory_builder_v1.html) in a modern browser. No installation, server, or internet connection is required.  
> فایل [`factory_builder_v1.html`](factory_builder_v1.html) را در مرورگر مدرن باز کنید. نیازی به نصب، سرور یا اینترنت نیست.

# FACTORY BUILDER — INDUSTRIAL EMPIRE V2
## Advanced Automation, Mega Factories & Industrial Expansion

### 1. Main Development Vision

Expand Factory Builder into a deep industrial automation and management simulation. The player starts with a small mining operation and gradually develops a massive industrial network capable of manufacturing advanced electronics, vehicles, aircraft, ships, rockets, and space stations.

The next version should focus on:
- More complex production chains and industrial systems.
- Smarter automation and factory planning.
- Large-scale logistics and transportation.
- Advanced energy management.
- A deeper economy and technology progression.
- Long-term objectives and meaningful endgame content.

The game must remain playable, balanced, and fully interactive rather than becoming a collection of decorative buildings and menus.

### 2. Preserve and Improve Existing Systems

Keep all genuinely implemented features in the current version. Before modifying the code, inspect the complete source and preserve existing mechanics, controls, save compatibility, and UI functionality.

Existing systems to retain and improve include:

- Mining iron, copper, coal, sand, gold, oil, and uranium.
- Smelters, workshops, refineries, and production recipes.
- Conveyor belts, bridges, splitters, junctions, and smart routing.
- Storage networks, filters, loading stations, and unloading stations.
- Trains and drones for long-distance transportation.
- Power consumption, coal, gas, solar, and nuclear power.
- Research blueprints and technology unlocks.
- Dynamic market prices and product sales.
- Land expansion and the 63-plot map structure.
- Factory advisor, production planner, automatic placement suggestions, and automatic production-line construction.
- Ghost blueprints, gradual construction, copy/paste, rotation, undo, and redo.
- Projects, achievements, sandbox mode, offline income, and permanent rebirth bonuses.
- Three save slots, file backup, tutorial, sound, and day/night cycle.

### 3. Advanced Production System

Expand the manufacturing system with additional industrial products and production stages.

**New production categories:**

- Advanced electronics: processors, GPUs, memory modules, servers, and AI chips.
- Industrial machinery: robotic arms, CNC machines, industrial printers, and automated assembly units.
- Construction materials: reinforced concrete, industrial steel, aluminum, and advanced composites.
- Energy equipment: solar panels, turbines, transformers, and large batteries.
- Advanced transportation: electric cars, cargo aircraft, high-speed trains, and autonomous vehicles.
- Space technology: satellite components, rocket stages, orbital modules, and advanced spacecraft.

Every advanced product should have a real recipe with identifiable input materials, production time, required machines, and research requirements.

### 4. Factory Automation 2.0

Upgrade the automation system to support larger and more complicated production networks.

Add:

- Multi-stage production planning.
- Automatic balancing of production lines.
- Smart distribution of materials between multiple factories.
- Priority-based resource routing.
- Automatic overflow management.
- Production statistics for every machine and production line.
- Detection of bottlenecks and unused machines.
- Automatic replacement suggestions for inefficient layouts.
- Factory-wide production targets.

The production planner should calculate the complete resource chain, including raw materials, intermediate products, machines, electricity, storage, and transportation requirements.

### 5. Advanced Logistics and Transportation

Expand the current train and drone systems.

**New transportation options:**

- Cargo trucks for medium-distance transportation.
- Large freight trains with additional wagon types.
- Faster industrial drones.
- Cargo aircraft for long-distance transportation.
- Automated distribution hubs.
- Multi-station transportation routes.

Add configurable transportation schedules, cargo priorities, capacity management, and route efficiency statistics.

### 6. Energy and Infrastructure

Make electricity management a deeper industrial challenge.

Add:

- Electricity networks and regional distribution.
- Power substations and transformers.
- Energy storage facilities.
- Solar farms and wind farms.
- Advanced gas and nuclear power plants.
- Emergency backup generators.
- Electricity consumption monitoring.
- Automatic power prioritization for important production lines.

Factories should react logically to power shortages. Critical production facilities can receive priority while less important machines temporarily slow down or shut down.

### 7. Research and Technology Tree

Expand the existing blueprint system into a structured technology tree.

Suggested research branches:

1. Mining and raw materials.
2. Metallurgy and industrial materials.
3. Manufacturing and machinery.
4. Electronics and computing.
5. Energy and power generation.
6. Logistics and transportation.
7. Automotive and aviation industries.
8. Space engineering and exploration.
9. Industrial automation and artificial intelligence.

Higher-level technologies should unlock more advanced machines, recipes, transportation systems, and construction options.

### 8. Economy and Industrial Market

Develop a more detailed economic simulation.

Add:

- Supply and demand affecting market prices.
- Different product market categories.
- Bulk sales contracts.
- Long-term industrial orders.
- Export opportunities.
- Production costs and profit reports.
- Maintenance and operating expenses.
- Special high-value contracts.

The player should be able to choose between selling raw materials, producing intermediate goods, or manufacturing expensive finished products.

### 9. Mega Projects and Endgame

Expand the existing project platform and rocket launch progression into a long-term industrial objective system.

Possible mega projects:

- A giant automated industrial complex.
- A national power network.
- A large-scale vehicle manufacturing facility.
- An advanced aircraft factory.
- A commercial space launch center.
- A modular orbital space station.

Each project should require several production stages, large quantities of materials, and a functioning industrial supply chain.

Completing major projects should unlock new technologies, permanent rewards, and additional progression opportunities.

### 10. Visual and Interface Improvements

Improve the visual quality while keeping the game readable and efficient.

- More detailed industrial buildings.
- Better conveyor and transportation animations.
- Visible production activity inside factories.
- Animated mining and power facilities.
- Improved lighting and shadows.
- Clearer resource and electricity indicators.
- Production charts and historical statistics.
- Better visual distinction between operating, idle, blocked, and unpowered buildings.
- Improved mobile and desktop interface layouts.

Add graphics settings with Low, Medium, and High presets. Use efficient rendering, object reuse, and level-of-detail techniques to keep large factories playable on weaker computers.

### 11. Save System and Performance

Preserve existing save files and introduce a safe migration process for new game versions.

Requirements:
- Reliable automatic saving.
- Multiple save slots.
- Import and export of factory layouts.
- Backup and recovery options.
- Efficient offline income calculation.
- Stable simulation at high building counts.
- No duplicated production or lost resources after loading.
- No broken conveyor connections or transportation routes after saving.
- Proper handling of large production networks.

### 12. Development Requirements

- Do not remove existing working features.
- Do not replace real mechanics with visual-only interfaces.
- Every new machine must have functional inputs, outputs, recipes, and power requirements where applicable.
- Every new transportation system must actually move products.
- Research unlocks must affect real gameplay.
- The production planner must generate valid and buildable layouts.
- Automatic construction must respect available land, resources, research, and money.
- Test save/load, undo/redo, large production chains, and power shortages.
- Fix errors and performance problems before adding more content.

### 13. Recommended Development Phases

**Phase 1 — Industrial Expansion**
- Add new machines and production recipes.
- Expand the technology tree.
- Improve factory statistics and production planning.

**Phase 2 — Logistics and Energy**
- Add trucks and advanced transportation.
- Improve electricity distribution.
- Introduce advanced storage and logistics hubs.

**Phase 3 — Economy and Mega Projects**
- Expand market simulation.
- Add industrial contracts.
- Develop large-scale projects and endgame progression.

**Phase 4 — Visual and Performance Upgrade**
- Improve building visuals and animations.
- Optimize large factories.
- Improve interface responsiveness and save reliability.

---

# کارخانه‌ساز — امپراتوری صنعتی نسخه ۲
## توسعه اتوماسیون، کارخانه‌های عظیم و گسترش صنعتی

### ۱. چشم‌انداز اصلی توسعه

هدف این نسخه تبدیل کارخانه‌ساز به یک شبیه‌ساز عمیق مدیریت و اتوماسیون صنعتی است.

بازیکن از یک معدن کوچک شروع می‌کند و به‌تدریج یک شبکه صنعتی عظیم می‌سازد که توانایی تولید قطعات الکترونیکی پیشرفته، وسایل نقلیه، هواپیما، کشتی، موشک و ایستگاه فضایی را دارد.

تمرکز نسخه جدید باید روی این موارد باشد:

- زنجیره‌های تولید پیچیده‌تر.
- اتوماسیون هوشمند و برنامه‌ریزی کارخانه.
- حمل‌ونقل و لجستیک در مقیاس بزرگ.
- مدیریت پیشرفته انرژی.
- اقتصاد و پیشرفت فناوری عمیق‌تر.
- اهداف بلندمدت و محتوای پایانی جذاب.

بازی باید کاملاً قابل‌بازی و تعاملی باقی بماند؛ نه اینکه فقط ساختمان‌ها و منوهای ظاهری به آن اضافه شوند.

### ۲. حفظ و بهبود سیستم‌های فعلی

تمام قابلیت‌هایی که واقعاً در نسخه فعلی پیاده‌سازی شده‌اند باید حفظ شوند. قبل از تغییر کد، سورس کامل بررسی شود تا مکانیک‌ها، کنترل‌ها، سازگاری ذخیره‌ها و عملکرد رابط کاربری آسیب نبینند.

سیستم‌های فعلی که باید حفظ و توسعه داده شوند:

- استخراج سنگ آهن، مس، زغال‌سنگ، ماسه، طلا، نفت و اورانیوم.
- کوره‌ها، کارگاه‌ها، پالایشگاه‌ها و دستورهای ساخت.
- تسمه‌نقاله، پل، تقسیم‌کننده، سه‌راهی و چهارراهی و مسیریابی هوشمند.
- شبکه انبارها، فیلترها، ایستگاه‌های بارگیری و تخلیه.
- قطارها و پهپادها برای حمل‌ونقل دوربرد.
- مصرف برق و نیروگاه‌های زغالی، گازی، خورشیدی و هسته‌ای.
- طرح‌های تحقیقاتی و بازکردن فناوری‌های جدید.
- قیمت‌های متغیر بازار و فروش محصولات.
- گسترش زمین و ساختار نقشه ۶۳ زمینی.
- مشاور کارخانه، برنامه‌ریز تولید، پیشنهاد محل ساخت و ساخت خودکار خط تولید.
- طرح‌های شبح، ساخت تدریجی، کپی و چسباندن، چرخش، برگشت و انجام دوباره.
- پروژه‌ها، دستاوردها، سندباکس، درآمد آفلاین و پاداش‌های دائمی شروع دوباره.
- سه اسلات ذخیره، پشتیبان‌گیری فایل، آموزش، صدا و چرخه شب و روز.

### ۳. سیستم تولید پیشرفته

سیستم تولید را با محصولات صنعتی و مراحل ساخت جدید گسترش بده.

**دسته‌بندی محصولات جدید:**

- الکترونیک پیشرفته: پردازنده، کارت گرافیک، حافظه، سرور و تراشه هوش مصنوعی.
- ماشین‌آلات صنعتی: بازوی رباتیک، دستگاه CNC، چاپگر صنعتی و تجهیزات مونتاژ خودکار.
- مصالح ساختمانی: بتن تقویت‌شده، فولاد صنعتی، آلومینیوم و کامپوزیت پیشرفته.
- تجهیزات انرژی: پنل خورشیدی، توربین، ترانسفورماتور و باتری بزرگ.
- حمل‌ونقل پیشرفته: خودروی برقی، هواپیمای باری، قطار سریع‌السیر و وسایل نقلیه خودران.
- فناوری فضایی: قطعات ماهواره، مراحل موشک، ماژول‌های مداری و فضاپیماهای پیشرفته.

هر محصول پیشرفته باید دستور ساخت واقعی، مواد ورودی مشخص، زمان تولید، دستگاه موردنیاز و پیش‌نیاز تحقیقاتی داشته باشد.

### ۴. نسخه دوم اتوماسیون کارخانه

سیستم اتوماسیون را برای پشتیبانی از شبکه‌های تولیدی بزرگ‌تر و پیچیده‌تر ارتقا بده.

قابلیت‌های جدید:

- برنامه‌ریزی تولید چندمرحله‌ای.
- متعادل‌سازی خودکار خطوط تولید.
- توزیع هوشمند مواد بین چند کارخانه.
- مسیریابی منابع بر اساس اولویت.
- مدیریت خودکار کالاهای اضافی.
- آمار تولید برای هر دستگاه و خط تولید.
- شناسایی گلوگاه‌ها و دستگاه‌های بدون استفاده.
- پیشنهاد خودکار برای اصلاح چیدمان‌های ناکارآمد.
- تعیین هدف تولید برای کل کارخانه.

برنامه‌ریز تولید باید کل زنجیره تأمین را محاسبه کند؛ از مواد خام و محصولات میانی تا تعداد دستگاه‌ها، برق، انبار و حمل‌ونقل موردنیاز.

### ۵. لجستیک و حمل‌ونقل پیشرفته

سیستم فعلی قطار و پهپاد را گسترش بده.

**وسایل حمل‌ونقل جدید:**

- کامیون باری برای مسیرهای متوسط.
- قطارهای باری بزرگ با انواع واگن.
- پهپادهای صنعتی سریع‌تر.
- هواپیماهای باری برای مسیرهای طولانی.
- مراکز توزیع خودکار.
- مسیرهای حمل‌ونقل چندایستگاهی.

امکان تنظیم برنامه حرکت، اولویت محموله، مدیریت ظرفیت و مشاهده آمار بهره‌وری مسیرها اضافه شود.

### ۶. انرژی و زیرساخت

مدیریت برق را به یک چالش صنعتی عمیق‌تر تبدیل کن.

قابلیت‌های جدید:

- شبکه توزیع برق.
- پست‌های برق و ترانسفورماتورها.
- تأسیسات ذخیره انرژی.
- مزارع خورشیدی و بادی.
- نیروگاه‌های گازی و هسته‌ای پیشرفته.
- ژنراتورهای اضطراری.
- نمایش دقیق مصرف برق.
- اولویت‌بندی خودکار مصرف‌کنندگان.

کارخانه‌ها باید در زمان کمبود برق واکنش منطقی داشته باشند. خطوط تولید مهم می‌توانند اولویت دریافت برق داشته باشند و دستگاه‌های کم‌اهمیت موقتاً کند یا خاموش شوند.

### ۷. درخت تحقیق و فناوری

سیستم فعلی طرح‌ها را به یک درخت فناوری ساختاریافته تبدیل کن.

شاخه‌های پیشنهادی:

۱. استخراج معدن و مواد خام  
۲. متالورژی و مواد صنعتی  
۳. تولید و ماشین‌آلات  
۴. الکترونیک و رایانش  
۵. انرژی و تولید برق  
۶. لجستیک و حمل‌ونقل  
۷. صنایع خودروسازی و هوانوردی  
۸. مهندسی و اکتشاف فضایی  
۹. اتوماسیون صنعتی و هوش مصنوعی  

فناوری‌های سطح بالاتر باید دستگاه‌ها، دستورهای ساخت، سیستم‌های حمل‌ونقل و امکانات ساختمانی پیشرفته‌تری را باز کنند.

### ۸. اقتصاد و بازار صنعتی

شبیه‌سازی اقتصادی را دقیق‌تر و عمیق‌تر کن.

قابلیت‌های جدید:

- تأثیر عرضه و تقاضا بر قیمت بازار.
- دسته‌بندی بازار محصولات.
- قراردادهای فروش عمده.
- سفارش‌های صنعتی بلندمدت.
- فرصت‌های صادراتی.
- گزارش هزینه تولید و سود.
- هزینه نگهداری و راه‌اندازی.
- قراردادهای ویژه با ارزش بالا.

بازیکن باید بتواند بین فروش مواد خام، تولید محصولات میانی یا ساخت محصولات نهایی گران‌قیمت تصمیم بگیرد.

### ۹. پروژه‌های عظیم و محتوای پایانی

سیستم سکوی پروژه و پیشرفت پرتاب موشک فعلی را به اهداف صنعتی بلندمدت گسترش بده.

پروژه‌های پیشنهادی:

- مجموعه صنعتی عظیم و کاملاً خودکار.
- شبکه بزرگ تولید و توزیع برق.
- کارخانه تولید انبوه وسایل نقلیه.
- کارخانه هواپیماسازی پیشرفته.
- مرکز پرتاب تجاری موشک.
- ایستگاه فضایی مدولار.

هر پروژه باید به چند مرحله تولید، حجم زیادی از منابع و یک زنجیره تأمین صنعتی فعال نیاز داشته باشد.

تکمیل پروژه‌های بزرگ باید فناوری‌های جدید، پاداش‌های دائمی و مسیرهای پیشرفت بیشتر را باز کند.

### ۱۰. ارتقای گرافیک و رابط کاربری

کیفیت بصری را افزایش بده، اما خوانایی و عملکرد بازی را حفظ کن.

- ساختمان‌های صنعتی با جزئیات بیشتر.
- انیمیشن بهتر تسمه‌ها و وسایل حمل‌ونقل.
- نمایش فعالیت تولید در کارخانه‌ها.
- انیمیشن استخراج معدن و نیروگاه‌ها.
- نورپردازی و سایه‌های بهتر.
- نمایش واضح‌تر منابع و وضعیت برق.
- نمودار تولید و آمار تاریخی.
- تفاوت بصری مشخص بین ساختمان فعال، بیکار، مسدود و بدون برق.
- بهبود رابط کاربری موبایل و دسکتاپ.

تنظیمات گرافیکی Low، Medium و High اضافه شود. برای اجرای کارخانه‌های بزرگ از رندر بهینه، استفاده مجدد از آبجکت‌ها و سطح جزئیات متغیر استفاده کن تا بازی روی سیستم‌های ضعیف هم قابل اجرا بماند.

### ۱۱. ذخیره‌سازی و عملکرد

فایل‌های ذخیره فعلی باید حفظ شوند و برای نسخه‌های جدید سیستم مهاجرت امن داشته باشی.

الزامات:

- ذخیره خودکار مطمئن.
- چند اسلات ذخیره.
- خروجی و ورودی چیدمان کارخانه.
- پشتیبان‌گیری و بازیابی.
- محاسبه بهینه درآمد آفلاین.
- اجرای پایدار با تعداد زیاد ساختمان.
- جلوگیری از تولید تکراری یا گم‌شدن منابع پس از بارگذاری.
- جلوگیری از خراب‌شدن اتصال تسمه‌ها و مسیرهای حمل‌ونقل پس از ذخیره.
- مدیریت صحیح شبکه‌های بزرگ تولید.

### ۱۲. الزامات توسعه

- هیچ قابلیت فعلی که واقعاً کار می‌کند حذف نشود.
- مکانیک‌های واقعی با رابط‌های نمایشی جایگزین نشوند.
- هر دستگاه جدید باید ورودی، خروجی، دستور ساخت و در صورت نیاز مصرف برق واقعی داشته باشد.
- هر سیستم حمل‌ونقل جدید باید واقعاً کالا جابه‌جا کند.
- تحقیقات باید روی گیم‌پلی اثر واقعی داشته باشند.
- برنامه‌ریز تولید باید چیدمان معتبر و قابل‌ساخت ایجاد کند.
- ساخت خودکار باید زمین، منابع، تحقیقات و پول موجود را رعایت کند.
- ذخیره و بارگذاری، برگشت و انجام دوباره، زنجیره‌های بزرگ تولید و کمبود برق آزمایش شوند.
- پیش از اضافه‌کردن محتوای بیشتر، خطاها و مشکلات عملکردی برطرف شوند.

### ۱۳. مراحل پیشنهادی توسعه

**فاز اول — گسترش صنعت**
- اضافه‌کردن دستگاه‌ها و دستورهای ساخت جدید.
- گسترش درخت فناوری.
- بهبود آمار کارخانه و برنامه‌ریزی تولید.

**فاز دوم — لجستیک و انرژی**
- اضافه‌کردن کامیون و حمل‌ونقل پیشرفته.
- بهبود توزیع برق.
- اضافه‌کردن مراکز لجستیک و انبارداری پیشرفته.

**فاز سوم — اقتصاد و پروژه‌های عظیم**
- توسعه شبیه‌سازی بازار.
- اضافه‌کردن قراردادهای صنعتی.
- ساخت پروژه‌های بزرگ و محتوای پایانی.

**فاز چهارم — ارتقای گرافیک و عملکرد**
- بهبود ظاهر ساختمان‌ها و انیمیشن‌ها.
- بهینه‌سازی کارخانه‌های بزرگ.
- بهبود واکنش‌پذیری رابط و اطمینان از ذخیره‌سازی.

---

**هدف نهایی:** تبدیل کارخانه‌ساز از یک بازی ساده استخراج و تولید به یک شبیه‌ساز صنعتی گسترده که در آن بازیکن بتواند از استخراج یک سنگ خام به ساخت یک امپراتوری صنعتی، تولید فناوری‌های پیشرفته و حتی ساخت تجهیزات فضایی برسد.
