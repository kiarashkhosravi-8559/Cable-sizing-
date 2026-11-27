# Cable-sizing-
import streamlit as st
import math

# تنظیمات صفحه
st.set_page_config(page_title="AI Cable Sizing Platform", layout="wide")

st.title("⚡ پلتفرم هوشمند محاسبه سطح مقطع کابل")
st.subheader("طراحی شده برای مهندسان برق و سیستم‌های کنترل فشار گاز")

# ایجاد دو ستون برای ورودی‌ها
col1, col2 = st.columns(2)

with col1:
    st.header("📥 مشخصات سیستم")
    voltage = st.number_input("ولتاژ سیستم (Volt)", value=400.0, step=11.0)
    power = st.number_input("توان الکتریکی (Watt)", value=10000.0, step=100.0)
    pf = st.slider("ضریب توان (Power Factor)", 0.1, 1.0, 0.8)
    length = st.number_input("طول کابل (Meter)", value=50.0)

with col2:
    st.header("⚙️ مشخصات کابل")
    material_res = st.selectbox("جنس رسانا", ["مس (Copper)", "آلومینیوم (Aluminum)"])
    resistivity = 0.0172 if material_res == "مس (Copper)" else 0.0282
    max_temp = st.slider("دمای مجاز (Celsius)", 50, 90, 70)

# --- بخش محاسبات مهندسی ---
st.divider()
st.header("📊 نتایج محاسبات")

# ۱. محاسبه جریان (I = P / (V * sqrt(3) * PF)) برای سیستم سه فاز
if voltage > 0:
    current = power / (math.sqrt(3) * voltage * pf)
    
    # ۲. محاسبه ساده سطح مقطع بر اساس جریان (فرمول تقریبی مهندسی)
    # در واقعیت این بخش باید با جداول استاندارد کابل‌ها مطابقت داشته باشد
    required_area = current / (5 * math.sqrt(max_temp/25)) # یک مدل ساده برای نمایش

    # نمایش نتایج در قالب کارت‌های گرافیکی
    res_col1, res_col2, res_col3 = st.columns(3)
    
    with res_col1:
        st.metric("جریان محاسبه شده", f"{current:.2f} A")
        
    with res_col2:
        st.metric("سطح مقطع پیشنهادی", f"{required_area:.2f} mm²")
        
    with res_col3:
        st.metric("نوع رسانا", material_res)

    # نمایش گرافیکی ساده
    st.bar_chart({"Required Area": [required_area]})

    st.success("✅ محاسبات با موفقیت انجام شد. لطفا با جداول استاندارد مطابقت دهید.")
else:
    st.error("لطفاً ولتاژ را درست وارد کنید.")

st.info("⚠️ هشدار: این یک ابزار کمکی است. برای پروژه‌های فشار قوی حتماً از جداول استاندارد IEC استفاده کنید.")
