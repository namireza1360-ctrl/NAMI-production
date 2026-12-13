# Arioone ERP

سامانه ERP ماژولار، چندسازمانی و فارسی/چندزبانه با معماری مستقل.

## فناوری‌های مصوب
- Frontend: HTML5, CSS3 و Vanilla JavaScript
- Backend: Python و FastAPI
- ORM و Migration: SQLAlchemy و Alembic
- Database: PostgreSQL
- Deployment target: Render
- Source control: GitHub

## وضعیت پروژه
پروژه در مرحله صفر (تحلیل نیازمندی) و مرحله یک (PRD) است. هنوز کدنویسی محصول و ایجاد/اتصال منابع اجرایی Render انجام نشده است؛ این کار پس از تأیید محدوده و معماری انجام می‌شود.

## اسناد
- [سند نیازمندی محصول (PRD)](docs/requirements.md)
- [ریسک‌ها و فرضیات اولیه](docs/risks.md)

## اصول غیرقابل مذاکره
- عدم استفاده از React/Vue/Angular و CSS frameworks
- عدم تغییر فناوری‌های مصوب بدون تأیید مالک محصول
- جداسازی داده‌ها در سطح شرکت و شعبه و اعمال کنترل دسترسی در Backend
- عدم استفاده از داده آزمایشی به‌عنوان داده واقعی
- حفظ پروژه‌های قبلی و منابع Render آن‌ها بدون تغییر
