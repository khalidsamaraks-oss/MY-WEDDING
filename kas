import React, { useState, useEffect } from 'react';
import { 
  Calendar, 
  MapPin, 
  Heart, 
  Users, 
  Car, 
  Music, 
  Home, 
  ChevronDown,
  QrCode,
  CalendarPlus,
  Sparkles,
  CheckCircle,
  Star
} from 'lucide-react';

const App = () => {
  const [timeLeft, setTimeLeft] = useState({
    يوم: 0,
    ساعة: 0,
    دقيقة: 0,
    ثانية: 0
  });

  // ==========================================
  // رابط "تأكيد الحضور" (Google Form) المحدث
  const rsvpLink = "https://forms.gle/pzifYRpxcTe8eAqJA"; 
  // ==========================================

  // Countdown logic
  useEffect(() => {
    const targetDate = new Date("2026-03-26T16:00:00").getTime();
    const interval = setInterval(() => {
      const now = new Date().getTime();
      const distance = targetDate - now;
      if (distance > 0) {
        setTimeLeft({
          يوم: Math.floor(distance / (1000 * 60 * 60 * 24)),
          ساعة: Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)),
          دقيقة: Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60)),
          ثانية: Math.floor((distance % (1000 * 60)) / 1000)
        });
      } else {
        clearInterval(interval);
      }
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  const schedule = [
    {
      time: "4:00 مساءً",
      event: "التجمع للفاردَة (للجميع)",
      location: "جامعة العلوم التطبيقية الخاصة",
      icon: <Users className="w-6 h-6" />,
      link: "https://www.google.com/maps/search/?api=1&query=Applied+Science+Private+University+Amman"
    },
    {
      time: "4:15 مساءً",
      event: "انطلاق الفاردَة إلى الصالة",
      location: "من الجامعة إلى قاعات لازورد",
      icon: <Car className="w-6 h-6" />,
      link: "" 
    },
    {
      time: "5:00 - 7:00 مساءً",
      event: "حفل الزفاف (للسيدات فقط)",
      location: "قاعات لازورد للاحتفالات",
      icon: <Music className="w-6 h-6" />,
      link: "https://maps.app.goo.gl/RwCf1R4cy5csRe7Y6"
    },
    {
      time: "5:30 مساءً",
      event: "زفة العريس (للرجال)",
      location: "أمام منزل والد العريس",
      icon: <Heart className="w-6 h-6" />,
      link: "https://maps.app.goo.gl/4dioNzrVw88GX6iGA" 
    },
    {
      time: "7:00 مساءً",
      event: "الاستقبال والتهاني (للرجال)",
      location: "منزل الدكتور منيف سمارة",
      icon: <Home className="w-6 h-6" />,
      link: "https://maps.app.goo.gl/4dioNzrVw88GX6iGA" 
    }
  ];

  return (
    <div className="min-h-screen bg-[#fcfaf5] text-[#3d1a42] font-sans overflow-x-hidden selection:bg-[#d4af37] selection:text-[#4a235a]" dir="rtl">
      
      {/* Background Decorative Gradients */}
      <div className="fixed inset-0 pointer-events-none z-0 opacity-40">
        <div className="absolute top-[-10%] right-[-10%] w-[50vw] h-[50vw] bg-[#e6d5a1] rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-blob"></div>
        <div className="absolute bottom-[-10%] left-[-10%] w-[50vw] h-[50vw] bg-[#d4c1d9] rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-blob animation-delay-2000"></div>
      </div>

      {/* Hero Section */}
      <section className="relative min-h-screen flex flex-col items-center justify-start text-center p-4 sm:p-6 z-10 pt-24 pb-12">
        <div className="animate-fade-in-up w-full max-w-6xl mx-auto flex flex-col items-center">
          
          <p className="text-sm md:text-xl tracking-[0.5em] mb-16 opacity-70 font-bold text-[#4a235a] uppercase">بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ</p>

          {/* 1. THE CONSULTANT DOCTOR - SUPREME ROYAL DESIGN */}
          <div className="max-w-4xl mb-24 relative px-6 w-full">
            <div className="flex flex-col items-center mb-6">
                <span className="text-[#d4af37] text-3xl md:text-5xl font-serif tracking-[0.4em] mb-4 opacity-90">يَتَشَرَّفُ</span>
                <div className="h-[2px] w-20 bg-gradient-to-r from-transparent via-[#d4af37] to-transparent"></div>
            </div>
            
            <div className="relative p-10 md:p-16 border-x-2 border-[#d4af37]/30 bg-white/30 backdrop-blur-[2px] rounded-[4rem] shadow-sm">
                {/* Royal Corner Decorations */}
                <div className="absolute top-0 right-0 w-24 h-24 border-t-4 border-r-4 border-[#d4af37] rounded-tr-[4rem] shadow-[-5px_5px_10px_rgba(212,175,55,0.1)]"></div>
                <div className="absolute top-0 left-0 w-24 h-24 border-t-4 border-l-4 border-[#d4af37] rounded-tl-[4rem] shadow-[5px_5px_10px_rgba(212,175,55,0.1)]"></div>
                <div className="absolute bottom-0 right-0 w-24 h-24 border-b-4 border-r-4 border-[#d4af37] rounded-br-[4rem] shadow-[-5px_-5px_10px_rgba(212,175,55,0.1)]"></div>
                <div className="absolute bottom-0 left-0 w-24 h-24 border-b-4 border-l-4 border-[#d4af37] rounded-bl-[4rem] shadow-[5px_-5px_10px_rgba(212,175,55,0.1)]"></div>
                
                <div className="flex flex-col items-center gap-4">
                    <span className="text-[#4a235a] text-2xl md:text-4xl tracking-[0.3em] font-serif font-bold uppercase border-b border-[#d4af37]/40 pb-2">المستشار الدكتور</span>
                    <h1 className="text-6xl md:text-[9rem] font-serif font-bold text-[#4a235a] leading-none drop-shadow-xl py-4" style={{ textShadow: "3px 6px 30px rgba(212, 175, 55, 0.4)" }}>
                      منيف فتحي سمارة
                    </h1>
                </div>
                
                <div className="mt-8 flex items-center justify-center gap-8">
                    <Star className="text-[#d4af37] fill-[#d4af37] animate-pulse" size={32} />
                    <div className="h-[1px] w-32 md:w-64 bg-gradient-to-r from-transparent via-[#d4af37] to-transparent"></div>
                    <Star className="text-[#d4af37] fill-[#d4af37] animate-pulse" size={32} />
                </div>
            </div>

            <h3 className="text-2xl md:text-5xl mt-14 opacity-95 text-[#2d2d2d] font-light leading-relaxed font-serif">
              بدعوة حضراتكم لتشريف حفل زفاف نجله
            </h3>
          </div>

          {/* 2. ARABIC LOGO & ROYAL NAMES */}
          <div className="relative mb-12 group">
            <div className="absolute inset-0 bg-gradient-to-r from-[#d4af37] to-[#8a6b23] rounded-full blur-3xl opacity-20 animate-pulse w-64 h-64 md:w-80 md:h-80 mx-auto"></div>
            <div className="relative w-64 h-64 md:w-80 md:h-80 rounded-full p-2 bg-gradient-to-tr from-[#d4af37] via-white to-[#a67c00] shadow-[0_20px_60px_rgba(212,175,55,0.4)] animate-float flex items-center justify-center bg-white z-10 overflow-hidden">
               <img 
                  src="https://i.ibb.co/HL61gmkb/image.jpg" 
                  alt="المخطوطة العربية" 
                  className="w-full h-full object-cover rounded-full border-[6px] border-white shadow-inner bg-white z-20"
               />
               <Sparkles className="absolute top-4 right-4 text-[#d4af37] w-12 h-12 animate-ping z-30 opacity-70" />
            </div>
          </div>

          <div className="flex flex-col md:flex-row items-center justify-center gap-8 md:gap-24 mb-24 z-20 w-full px-2">
            <div className="flex flex-col items-center group">
                <span className="text-[#d4af37] text-2xl font-serif mb-4 opacity-80 tracking-[0.4em] uppercase font-bold">العريس</span>
                <div className="relative">
                  <h1 className="text-8xl sm:text-9xl md:text-[11rem] text-[#4a235a] font-diwani-style leading-none transform transition-transform group-hover:scale-105 duration-700" style={{ textShadow: "4px 8px 30px rgba(212, 175, 55, 0.4)"}}>خالد</h1>
                </div>
                <div className="w-[180%] h-[3px] bg-gradient-to-r from-transparent via-[#d4af37] to-transparent mt-8 opacity-60"></div>
            </div>

            <div className="relative flex items-center justify-center w-24 h-24 sm:w-32 sm:h-32 my-8 md:my-0">
               <Heart className="absolute -translate-x-8 text-[#d4af37] animate-pulse drop-shadow-xl" size={90} strokeWidth={0.5} fill="none" />
               <Heart className="absolute translate-x-8 text-[#4a235a] opacity-90 drop-shadow-xl" size={90} strokeWidth={0.5} fill="none" />
               <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 text-[#d4af37] opacity-60 text-5xl animate-pulse">❖</div>
            </div>

            <div className="flex flex-col items-center group">
                <span className="text-[#d4af37] text-2xl font-serif mb-4 opacity-80 tracking-[0.4em] uppercase font-bold">العروس</span>
                <div className="relative">
                  <h1 className="text-8xl sm:text-9xl md:text-[11rem] text-[#4a235a] font-diwani-style leading-none transform transition-transform group-hover:scale-105 duration-700" style={{ textShadow: "4px 8px 30px rgba(212, 175, 55, 0.4)"}}>شيماء</h1>
                </div>
                <div className="w-[180%] h-[3px] bg-gradient-to-r from-transparent via-[#d4af37] to-transparent mt-8 opacity-60"></div>
            </div>
          </div>

          {/* 3. ENGLISH LOGO & NAMES */}
          <div className="relative mb-10 group mt-16">
            <div className="absolute inset-0 bg-gradient-to-r from-[#e0e0e0] to-[#ffffff] rounded-full blur-2xl opacity-40 w-48 h-48 md:w-64 md:h-64 mx-auto"></div>
            <div className="relative w-48 h-48 md:w-64 md:h-64 rounded-full p-1 bg-gradient-to-tr from-[#9e9e9e] via-white to-[#e0e0e0] shadow-2xl animate-float flex items-center justify-center bg-white z-10" style={{ animationDelay: '1.5s' }}>
               <img 
                  src="https://i.postimg.cc/ykCq25rz/image.jpg" 
                  alt="English Monogram" 
                  className="w-full h-full object-cover rounded-full border-[4px] border-white shadow-inner bg-white"
               />
            </div>
          </div>

          <div className="flex flex-col md:flex-row items-center justify-center gap-10 md:gap-20 mb-32 z-20 w-full px-2 dir-ltr" dir="ltr">
            <div className="flex flex-col items-center group">
                <span className="text-[#a3a3a3] text-sm md:text-lg tracking-[0.6em] uppercase mb-6 font-serif opacity-70 font-bold">The Groom</span>
                <h1 className="text-7xl sm:text-9xl md:text-[8rem] text-[#4a235a] font-great-vibes leading-none drop-shadow-lg transition-all duration-500 group-hover:text-[#3d1a42]">Khalid</h1>
            </div>
            
            <div className="relative flex items-center justify-center w-20 h-20">
               <Heart className="absolute -translate-x-5 text-[#a3a3a3] opacity-60 animate-pulse" size={60} strokeWidth={0.8} fill="none" />
               <Heart className="absolute translate-x-5 text-[#4a235a] opacity-80" size={60} strokeWidth={0.8} fill="none" />
            </div>

            <div className="flex flex-col items-center group">
                <span className="text-[#a3a3a3] text-sm md:text-lg tracking-[0.6em] uppercase mb-6 font-serif opacity-70 font-bold">The Bride</span>
                <h1 className="text-7xl sm:text-9xl md:text-[8rem] text-[#4a235a] font-great-vibes leading-none drop-shadow-lg transition-all duration-500 group-hover:text-[#3d1a42]">Shimaa</h1>
            </div>
          </div>

          {/* FINAL PHRASE */}
          <p className="text-3xl md:text-6xl tracking-wide opacity-100 mb-16 text-[#d4af37] font-bold bg-[#4a235a] px-20 py-10 rounded-[5rem] shadow-[0_30px_80px_rgba(74,35,90,0.5)] border-2 border-[#d4af37]/50 max-w-6xl leading-relaxed">
            يزدان حفلنا بتشريفكم، وتكتمل سعادتنا بحضوركم الكريم
          </p>
          
          <div className="animate-bounce mt-12 cursor-pointer" onClick={() => window.scrollTo({top: window.innerHeight, behavior: 'smooth'})}>
            <ChevronDown size={80} className="text-[#d4af37] transition-all opacity-30 hover:opacity-100" />
          </div>
        </div>
      </section>

      {/* Countdown Section */}
      <section className="py-28 relative z-10 bg-white/70 backdrop-blur-xl border-y border-[#d4af37]/30">
        <div className="container mx-auto px-6 max-w-5xl text-center">
          <h3 className="font-serif text-4xl md:text-6xl mb-16 text-[#4a235a] font-bold tracking-tight">العد التنازلي لفرحتنا</h3>
          <div className="flex justify-center gap-4 sm:gap-12 dir-ltr" dir="ltr">
            {Object.entries(timeLeft).map(([unit, value], index) => (
              <div key={index} className="flex flex-col items-center">
                <div className="w-28 h-28 sm:w-44 sm:h-44 bg-white rounded-[3rem] shadow-[0_25px_60px_rgb(212,175,55,0.22)] flex items-center justify-center border-2 border-[#d4af37]/40 mb-6 transform hover:scale-105 transition-transform">
                  <span className="text-6xl sm:text-9xl font-bold text-[#4a235a] tracking-tighter">{value.toString().padStart(2, '0')}</span>
                </div>
                <span className="text-xl sm:text-3xl font-bold text-[#d4af37] uppercase tracking-[0.3em]">{unit}</span>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Date Section */}
      <section className="py-36 bg-gradient-to-br from-[#4a235a] via-[#3d1a42] to-[#2c1336] text-white text-center relative overflow-hidden z-10 shadow-2xl border-y-[12px] border-[#d4af37]">
        <div className="absolute inset-0 bg-[url('https://www.transparenttextures.com/patterns/stardust.png')] opacity-40"></div>
        <div className="container mx-auto px-6 relative z-10">
          <Calendar className="mx-auto mb-14 text-[#d4af37]" size={100} strokeWidth={1} />
          <h2 className="text-8xl md:text-[11rem] font-serif mb-10 tracking-wide drop-shadow-2xl text-[#d4af37]">الخميس</h2>
          <p className="text-4xl md:text-7xl tracking-[0.3em] opacity-95 font-light mb-16 drop-shadow-md">٢٦ مارس (آذار) ٢٠٢٦</p>
          <div className="w-96 h-px bg-gradient-to-r from-transparent via-[#d4af37] to-transparent mx-auto mb-16"></div>
          <h2 className="text-6xl md:text-8xl mb-8 tracking-widest font-great-vibes text-[#d4af37]">Thursday</h2>
          <p className="text-3xl md:text-5xl tracking-[0.2em] opacity-80 font-light mb-24 uppercase">March 26, 2026</p>
          <a 
            href="https://calendar.google.com/calendar/render?action=TEMPLATE&text=زفاف+خالد+وشيماء&dates=20260326T140000Z/20260326T190000Z&details=نتشرف+بحضوركم+حفل+زفافنا&location=عمان"
            target="_blank"
            rel="noopener noreferrer"
            className="inline-flex items-center gap-6 bg-[#d4af37] hover:bg-[#c5a059] text-[#4a235a] px-20 py-8 rounded-full transition-all text-3xl md:text-5xl font-bold shadow-2xl hover:-translate-y-3 border-2 border-[#f3e5ab]"
          >
            <CalendarPlus size={50} />
            إضافة إلى التقويم
          </a>
        </div>
      </section>

      {/* Schedule Section */}
      <section className="py-36 px-6 max-w-5xl mx-auto relative z-10">
        <div className="text-center mb-32">
          <h3 className="text-6xl md:text-8xl font-serif inline-block text-[#4a235a] relative pb-8 font-bold tracking-tight border-b-4 border-[#d4af37]">
            بَرْنَامَجُ الاحْتِفَالِ
          </h3>
        </div>
        
        <div className="space-y-24 relative">
          <div className="absolute right-[31px] md:right-[47px] top-12 bottom-12 w-[6px] bg-gradient-to-b from-[#d4af37] via-[#4a235a] to-[#d4af37] opacity-30 rounded-full"></div>

          {schedule.map((item, index) => (
            <div key={index} className="relative pr-24 md:pr-40 group hover:-translate-y-3 transition-all duration-700">
              <div className="absolute right-0 top-2 w-20 h-20 md:w-24 md:h-24 rounded-full bg-white shadow-[0_15px_40px_rgba(212,175,55,0.3)] border-4 border-[#f9f5eb] flex items-center justify-center z-10 group-hover:bg-[#d4af37] group-hover:text-white group-hover:border-[#d4af37] text-[#d4af37] transition-all duration-700">
                {item.icon}
              </div>
              
              <div className="bg-white p-12 md:p-20 rounded-[4rem] shadow-[0_20px_80px_rgb(0,0,0,0.08)] border-2 border-[#f9f5eb] relative overflow-hidden group-hover:shadow-[0_40px_100px_rgba(212,175,55,0.25)] transition-all">
                <div className="absolute top-0 right-0 w-6 h-full bg-gradient-to-b from-[#d4af37] to-[#4a235a] opacity-0 group-hover:opacity-100 transition-all duration-500"></div>
                <span className="inline-block bg-[#f9f5eb] text-[#4a235a] px-10 py-4 rounded-full font-bold text-2xl md:text-3xl mb-10 border-2 border-[#d4af37]/20">
                  {item.time}
                </span>
                <h4 className="text-4xl md:text-6xl font-bold mb-8 text-[#4a235a] leading-tight drop-shadow-sm">{item.event}</h4>
                <p className="text-2xl md:text-4xl text-gray-500 mb-12 font-medium leading-relaxed">{item.location}</p>
                {item.link && (
                  <a 
                    href={item.link} 
                    target="_blank" 
                    rel="noopener noreferrer"
                    className="inline-flex items-center gap-6 text-2xl md:text-4xl text-[#d4af37] hover:text-white font-bold bg-[#fcfaf5] hover:bg-[#d4af37] px-14 py-8 rounded-[3rem] border-2 border-[#d4af37]/30 hover:border-[#d4af37] transition-all shadow-lg"
                  >
                    <MapPin size={40} />
                    عرض الموقع الدقيق
                  </a>
                )}
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* RSVP Section */}
      <section id="attendance" className="py-40 bg-white text-center px-6 relative z-10 border-t-4 border-[#d4af37]/40">
        <div className="max-w-5xl mx-auto">
          <Heart className="mx-auto mb-16 text-[#d4af37] opacity-40 animate-pulse" size={120} />
          
          <div className="inline-block bg-gradient-to-r from-[#fcfaf5] via-[#f9f5eb] to-[#fcfaf5] px-20 py-10 rounded-full mb-28 shadow-inner border-2 border-[#d4af37]/20">
             <p className="text-[#4a235a] font-bold text-4xl md:text-6xl leading-tight">
                نرجو الالتزام بالمواعيد لتكتمل فرحتنا بكم
             </p>
          </div>
          
          <div className="bg-gradient-to-b from-[#4a235a] to-[#2c1336] p-20 md:p-36 rounded-[6rem] border-[12px] border-[#d4af37] shadow-[0_50px_120px_rgba(74,35,90,0.6)] relative overflow-hidden">
            <div className="absolute top-0 right-0 w-[500px] h-[500px] bg-[#d4af37] rounded-full filter blur-[150px] opacity-20"></div>
            <div className="absolute bottom-0 left-0 w-[500px] h-[500px] bg-[#d4af37] rounded-full filter blur-[150px] opacity-20"></div>
            
            <div className="relative z-10 flex justify-center mb-14">
                <div className="p-10 bg-white/10 rounded-full backdrop-blur-xl border-2 border-white/30 animate-bounce">
                    <CheckCircle className="text-[#d4af37]" size={100} />
                </div>
            </div>

            <h4 className="text-7xl md:text-[10rem] font-serif mb-12 text-white relative z-10 drop-shadow-2xl">تأكيد الحضور</h4>
            <p className="text-3xl md:text-5xl text-[#f3e5ab] mb-24 font-light relative z-10 opacity-95 leading-relaxed tracking-wide">
                بمسحه أو بالضغط عليه <br className="md:hidden" /> تكتمل فرحتنا بك
            </p>
            
            <a 
              href={rsvpLink}
              target="_blank"
              rel="noopener noreferrer"
              className="group w-full sm:w-auto min-w-[450px] mx-auto bg-[#d4af37] hover:bg-[#c5a059] text-[#4a235a] py-12 px-20 rounded-[4rem] font-extrabold shadow-[0_25px_60px_rgba(212,175,55,0.5)] active:scale-95 transition-all flex items-center justify-center gap-8 text-4xl md:text-6xl relative z-10 cursor-pointer overflow-hidden border-2 border-white/30"
            >
              <div className="absolute inset-0 bg-white/20 translate-x-[-100%] group-hover:translate-x-[100%] transition-transform duration-1000"></div>
              <QrCode size={60} className="group-hover:rotate-12 transition-transform" />
              تأكيد الحضور
            </a>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="py-32 text-center text-[#4a235a] bg-[#fcfaf5] relative z-10 border-t-2 border-[#d4af37]/30">
        <p className="font-bold font-serif text-5xl md:text-7xl leading-relaxed mb-8 px-6">بارك الله لهما وبارك عليهما وجمع بينهما في خير</p>
        <p className="mt-8 opacity-40 font-serif text-5xl tracking-[0.6em] text-[#d4af37]">٢٠٢٦</p>
      </footer>

      <style dangerouslySetInnerHTML={{ __html: `
        @import url('https://fonts.googleapis.com/css2?family=Aref+Ruqaa:wght@400;700&family=Amiri:wght@400;700&family=Great+Vibes&family=Tajawal:wght@300;400;500;700;800&display=swap');
        
        body { font-family: 'Tajawal', sans-serif; scroll-behavior: smooth; background: #fcfaf5; }
        .font-diwani-style { font-family: 'Aref Ruqaa', serif; font-weight: normal !important; }
        .font-great-vibes { font-family: 'Great Vibes', cursive; font-weight: normal !important; }
        .font-serif { font-family: 'Amiri', serif; font-weight: bold; }
        
        .animate-fade-in-up { animation: fadeInUp 1.8s ease-out forwards; }
        .animate-float { animation: float 6s ease-in-out infinite; }
        .animate-blob { animation: blob 8s infinite; }
        .animate-spin-slow { animation: spin 8s linear infinite; }
        
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(100px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes float { 0% { transform: translateY(0px) rotate(0deg); } 50% { transform: translateY(-30px) rotate(1deg); } 100% { transform: translateY(0px) rotate(0deg); } }
        @keyframes blob { 0% { transform: translate(0px, 0px) scale(1); } 33% { transform: translate(50px, -70px) scale(1.1); } 66% { transform: translate(-40px, 40px) scale(0.9); } 100% { transform: translate(0px, 0px) scale(1); } }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        
        ::-webkit-scrollbar { width: 14px; }
        ::-webkit-scrollbar-track { background: #fcfaf5; }
        ::-webkit-scrollbar-thumb { background: #d4af37; border-radius: 10px; border: 4px solid #fcfaf5; }
        ::-webkit-scrollbar-thumb:hover { background: #4a235a; }
      `}} />
    </div>
  );
};

export default App;
