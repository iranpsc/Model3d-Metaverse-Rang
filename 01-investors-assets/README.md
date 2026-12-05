<div dir="rtl">

# 📂 دارایی‌های سرمایه‌گذاران و کلان‌مالکان (`01-investors-assets`)
### Investors & Major Landowners Assets | استاندارد اجرایی `MR-3D-EXEC-V5.0`

---

## ۱. معرفی و کاربرد این دایرکتوری
این شاخه مختص مدل‌های سه‌بعدی اختصاصی است که به سفارش سرمایه‌گذاران و کلان‌مالکان طراحی، استانداردسازی و در متارنگ و سامانه سه‌بعدی متا (3DMeta) ثبت می‌شوند.

* **مخاطبان و مالکان مجاز:** سرمایه‌گذاران رسمی، مالکان جزایر و ابرپروژه‌های متارنگ (مانند پروژه‌های جزیره آریانا و سرمایه‌گذار `BN-1000`).
* **مسیر توسعه مجاز:** Track 1 (سفارش رسمی مبتنی بر Issue)

---

## ۲. ساختار دقیق پوشه‌بندی و فایل‌های الزامی
هر مدل در این شاخه باید دقیقاً در ساختار ۴ سطحی زیر قرار گیرد:

</div>

```text
01-investors-assets/
└── <primary_owner_id>/                 # مثال: BN-1000
    └── <model_slug>/                   # مثال: lighthouse (فقط حروف کوچک انگلیسی و خط تیره)
        └── <version_or_variant>/       # مثال: v1
            ├── model.glb               # فایل اصلی مدل سه‌بعدی (.glb یا .gltf با Git LFS)
            ├── renders/                # الزامی: حداقل ۲ تصویر رندر باکیفیت (.png / .jpg / .webp)
            │   ├── front.png
            │   └── perspective.png
            ├── textures/               # اختیاری/طبق ایشو: فایل‌های تکسچر جداگانه (.png, .ktx2, .webp)
            ├── product-detail.json     # شناسنامه فنی (تولید خودکار توسط تستر محلی یا CI)
            ├── owners.json             # دفترکل مالکین تجاری (مدیریت خودکار توسط سامانه 3DMeta)
            └── derivative-config.json  # فقط در مسیر ۲ (توسعه شخصی بدون Issue)
```

<div dir="rtl">

### قوانین اختصاصی این شاخه
- **مالکیت اصلی (`primary_owner_id`):** باید دقیقاً برابر با شناسه سرمایه‌گذار یا کد کاربری رسمی (مانند `BN-1000`) باشد.
- **مسیر الزامی:** تمام مدل‌های این شاخه باید از طریق **مسیر ۱ (ثبت Issue تخصصی از میان ۱۲ دسته)** سفارش‌گذاری و با پیوند `Closes #<IssueNumber>` در Pull Request تحویل داده شوند.
- **نام‌گذاری نسخه:** پوشه نسخه باید دقیقاً با فرمت رسمی `v1`، `v2`، `v3` و ... باشد.

---

## ۳. ۱۲ دسته تخصصی و قوانین اعتبارسنجی خودکار (Zero-Override)
موتور تحلیلگر `pre-merge-3d-analysis` بسته به برچسب دسته در Issue (یا فیلد `asset_type` در `derivative-config.json`)، پلاگین تخصصی مربوطه را اجرا می‌کند:

</div>

| کد دسته (`asset_type`) | عنوان تخصصی | پلاگین اعتبارسنجی خودکار (CI Validator) |
| :--- | :--- | :--- |
| `building` | سازه، معماری و ساختمان | تراز کف روی `Y=0`، نورپردازی شب (`Emissive`)، ابعاد و متراژ (`±2%`) |
| `avatar` | آواتار و کاراکتر انسانی | اسکلت استاندارد **Ready Player Me**، سقف استخوان، وزن‌دهی و **الزام Blendshapes** |
| `vehicle` | وسایل نقلیه (۱۰ زیرنوع) | تفکیک مش‌ها و Nodeهای الزامی **Unity 6** (خودرو، هلیکوپتر، قایق، موتور و...) |
| `wearable` | پوشاک و اکسسوری آواتار | انطباق Skinning با اسکلت RPM و بهینه‌سازی مش |
| `urban-prop` | مبلمان و المان‌های شهری | تراز کف `Y=0`، سقف پالیگان و تکسچرهای بهینه |
| `interior-decor` | دکوراسیون و مبلمان داخلی | تراز کف `Y=0` و تناسب ابعادی دقیق |
| `foliage-nature` | پوشش گیاهی و طبیعت | بررسی بهینه‌سازی `Alpha Cutout (MASK)` برای WebGL/VR |
| `tech-gadget` | گجت‌ها و تجهیزات دیجیتال | تفکیک مش نمایشگر (`Screen_Mesh`) و متریال‌های نورانی |
| `art-sculpture` | آثار هنری و مجسمه‌ها | تراز کف `Y=0` و حفظ جزئیات در سقف پالیگان |
| `modular-kit` | پکیج‌ها و کیت‌های ماژولار | بررسی ساختار چندقطعه (`Meshes`) و مقیاس یکپارچه |
| `animation-pack` | پکیج‌های انیمیشن | بررسی وجود کلیپ‌های انیمیشن (`Animation Clips`) استاندارد |
| `environment-vfx` | محیط و افکت‌های بصری | بررسی متریال‌ها و بهینه‌سازی رندر محیطی |

<div dir="rtl">

---

## ۴. چک‌لیست استانداردهای عمومی تحویل (Core Rules)
پیش از ارسال Pull Request، رعایت موارد زیر برای عبور از دروازه `Zero-Override` الزامی است:
1. **سقف حجم بسته (Git LFS Cap):** مجموع حجم کل پوشه نسخه باید کمتر یا مساوی **`100 MB`** باشد.
2. **فرمت مدل:** فایل اصلی باید با فرمت استاندارد **`.glb`** یا **`.gltf`** باشد (فایل‌های سنگین به‌صورت خودکار توسط `.gitattributes` روی Git LFS مدیریت می‌شوند).
3. **تصاویر رندر (`renders/`):** وجود حداقل **۲ تصویر رندر** واضح الزامی است (رنگ‌های غالب `HEX` نیز از همین تصاویر استخراج می‌شوند).
4. **تلورانس ابعادی:** ابعاد واقعی مدل (طول، عرض، ارتفاع، متراژ) باید در بازه **`±۲٪`** مقادیر ثبت‌شده در Issue باشد.

---

## ۵. راهنمای گام‌به‌گام ثبت Issue و تحویل مدل (Workflow)

1. **ثبت یا دریافت Issue (مسیر ۱):** از تب **Issues $\leftarrow$ New issue** فرم تخصصی یکی از ۱۲ دسته بالا را پر کنید. اگر مدل شما نسخه جدیدی از یک مدل قبلی است، مسیر مدل مرجع را از [`catalog/CATALOG.md`](../catalog/CATALOG.md) کپی کنید تا ربات لینک‌ساز (`Issue Auto-Linker`) دستور دانلود سریع آن را ثبت کند.
2. **تست محلی پیش از Push (توصیه اکید):** پوشه مدل خود را با ابزار گرافیکی **`MetaRang-3D-Tester-V5.exe`** (قابل دانلود از تب Actions) یا اسکریپت `scripts/analyze_3d_model.py` تست کنید تا از `PASS` شدن همه معیارها مطمئن شوید.
3. **ارسال Pull Request:**
   - یک برنچ جدید از `main` بسازید (مثلاً `feat/lighthouse-v1`).
   - فایل‌ها را در مسیر `01-investors-assets/BN-1000/lighthouse/v1/` قرار دهید و Push کنید.
   - یک Pull Request به `main` باز کنید و در توضیحات آن عبارت `Closes #<IssueNumber>` را بنویسید (در مسیر ۲ نیازی به شماره ایشو نیست و وجود `derivative-config.json` کافی است).
4. **تایید خودکار و انتشار:** پس از سبز شدن چک **`pre-merge-3d-analysis`** و تایید (Approve) مدیر مخزن، مدل با **Squash Merge** وارد `main` شده و به‌صورت خودکار در **کاتالوگ زنده** و **سامانه سه‌بعدی متا (`3DMeta-Shop`)** منتشر می‌شود.

</div>
# BN-1000 | Lighthouse – Ariana Island
## Project Development Log & Documentation

**Project:** MetaRang Metaverse  
**Asset:** Lighthouse  
**Task ID:** BN-1000  
**Version:** 1.0  
**Branch:** `feat/lighthouse`  
**Status:** Prepared for Technical Review

---

## 1. Project Overview

This document records the development and preparation process of the 3D Lighthouse asset for Ariana Island in the MetaRang metaverse.

It serves as a development log, technical reference, and delivery checklist for this asset.

## 2. Project Preparation

The project directory was organized to keep source files, exported models, textures, and preview images separate.

The following structure was prepared:

```text
bn-1000/
└── lighthouse/
    └── v1/
        ├── gltf/
        ├── source/
        ├── textures/
        └── preview/
```

## 3. Modeling and Asset Preparation

The lighthouse 3D model was prepared with the following specifications:

- Asset name: Lighthouse
- Target location: Ariana Island
- Measurement system: Metric
- Approximate height: 10–12 meters
- Target floor area: At least 50 square meters
- Source format: Blender (`.blend`)
- Export format: glTF 2.0

## 4. Export and File Preparation

The following deliverables were prepared:

- glTF model export
- Blender source project
- Texture assets
- Preview renders
- Backup export file

Main export filename:

`lighthouse_test.gltf`

Backup filename:

`lighthouse_test_backup.gltf`

## 5. Texture Validation

Texture references were checked as part of the export preparation process.

Validation results:

| Check | Result |
|---|---:|
| Valid texture references | 56 |
| Broken texture references | 0 |

## 6. Preview Images

Five preview images were prepared to document the model visually.

| Property | Value |
|---|---|
| Format | PNG |
| Resolution | 1536 × 1024 |
| Number of images | 5 |
| Total image size | Approximately 8.68 MB |

The preview images are stored in the `preview/` directory.

## 7. Git and Repository Preparation

The local Git environment was prepared for project delivery.

Completed preparation:

- Git for Windows installed
- Git LFS installed
- Local repository configured
- Development branch created: `bn-1000-lighthouse-v1`
- Project files added to the local repository directory

Repository access was checked. Direct push was rejected because the GitHub account did not have write permission to the original repository.

The alternative Fork and Pull Request workflow is pending confirmation.

## 8. Quality Assurance Checklist

- [x] Project directory prepared
- [x] 3D model prepared
- [x] Blender source file prepared
- [x] glTF 2.0 export prepared
- [x] Texture references checked
- [x] Preview images prepared
- [x] Backup export prepared
- [ ] Final technical review
- [ ] Git commit and push
- [ ] Pull Request submission
- [ ] Automated repository checks
- [ ] Final approval and merge

## 9. Current Project Status

The Lighthouse asset and its supporting files have been prepared locally.

The remaining work involves repository integration, technical review, automated checks, and final approval.

## 10. Development Notes

This document will be updated as the project progresses.

Future updates should include:

- Technical review feedback
- Model corrections
- Export changes
- Validation results
- Pull Request information
- Final delivery confirmation

---

**Project:** BN-1000 – Lighthouse  
**Platform:** MetaRang Metaverse  
**Documentation:** Development Log – Version 1.0
