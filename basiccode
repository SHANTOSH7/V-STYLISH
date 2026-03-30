import React, { useState, useEffect, useRef } from 'react';
import { initializeApp, getApps } from 'firebase/app';
import { 
  getAuth, 
  onAuthStateChanged, 
  signInWithPopup, 
  GoogleAuthProvider, 
  signOut,
  signInWithCustomToken,
  signInAnonymously
} from 'firebase/auth';
import { 
  Users, Sparkles, Shirt, Send, ChevronRight, Trash2, X, PlusCircle, 
  ArrowRight, Loader2, Plus, ArrowLeft, LayoutDashboard, Search, 
  Camera, AlertTriangle, Lightbulb, Scale, Sun, Moon, Upload, Zap, 
  ClipboardList, Check, Image as ImageIcon, Heart, Trophy, Star, Mail, Lock,
  Palette, Globe, Layers, ShieldCheck
} from 'lucide-react';

// --- FIREBASE CONFIGURATION ---
const firebaseConfig = typeof __firebase_config !== 'undefined' 
  ? JSON.parse(__firebase_config) 
  : {
      apiKey: "PREVIEW_ONLY",
      authDomain: "v-stylist.firebaseapp.com",
      projectId: "v-stylist",
      storageBucket: "v-stylist.appspot.com",
      messagingSenderId: "12345",
      appId: "12345"
    };

const GEMINI_API_KEY = "AIzaSyCz4KWg0Kbqv3kV5MK6jGkPy5RHTldasRU";

// Initialize Firebase safely
let auth = null;
let googleProvider = null;
try {
  const app = getApps().length === 0 ? initializeApp(firebaseConfig) : getApps()[0];
  auth = getAuth(app);
  googleProvider = new GoogleAuthProvider();
} catch (e) { console.warn("Firebase skipped"); }

// --- UI SUB-COMPONENTS ---
const SidebarItem = ({ icon, label, active, onClick, darkMode }) => (
  <button onClick={onClick} className={`w-full flex items-center gap-3 px-5 py-4 rounded-2xl transition-all font-bold group ${
    active 
      ? `${darkMode ? 'bg-red-600 shadow-xl shadow-red-900/40 text-white' : 'bg-[#5d4037] shadow-xl shadow-brown-900/40 text-[#fdf6e3]'}` 
      : `${darkMode ? 'text-slate-500 hover:text-white hover:bg-red-600/10' : 'text-[#8d6e63] hover:text-[#3e2723] hover:bg-[#efebe9]'}`
  }`}>
    <span className={`${active ? '' : 'group-hover:scale-110 transition-transform'}`}>{icon}</span>
    <span className="text-sm uppercase tracking-wider">{label}</span>
  </button>
);

const FeatureCard = ({ icon, title, desc, isDarkMode }) => (
  <div className={`p-8 rounded-[2.5rem] border transition-all hover:translate-y-[-8px] duration-500 ${isDarkMode ? 'bg-[#0a0a0a] border-white/5 hover:border-red-600/30 shadow-2xl' : 'bg-[#f5ebd1] border-[#d2b48c] shadow-xl hover:shadow-2xl'}`}>
    <div className={`w-14 h-14 rounded-2xl flex items-center justify-center mb-6 ${isDarkMode ? 'bg-red-600/10 text-red-600' : 'bg-[#5d4037]/10 text-[#5d4037]'}`}>
      {icon}
    </div>
    <h3 className="text-xl font-black uppercase mb-3 tracking-tight">{title}</h3>
    <p className={`text-sm leading-relaxed font-medium ${isDarkMode ? 'text-slate-400' : 'text-[#8d6e63]'}`}>{desc}</p>
  </div>
);

const App = () => {
  // --- NAVIGATION & THEME STATE ---
  const [view, setView] = useState('landing'); 
  const [activeTab, setActiveTab] = useState('dashboard');
  const [isDarkMode, setIsDarkMode] = useState(() => {
    const saved = localStorage.getItem('v_stylist_theme_final');
    return saved !== null ? saved === 'dark' : true; 
  });

  // --- USER & AUTH STATE ---
  const [user, setUser] = useState(null);
  const [authLoading, setAuthLoading] = useState(true);

  // --- DATA STATE ---
  const [profiles, setProfiles] = useState(() => {
    const saved = localStorage.getItem('v_profiles_final');
    return saved ? JSON.parse(saved) : [{ id: 'primary', name: 'Me', height: '175', weight: '70', bodyType: 'Athletic', faceShape: 'Oval' }];
  });

  const [wardrobe, setWardrobe] = useState(() => {
    const saved = localStorage.getItem('v_wardrobe_final');
    return saved ? JSON.parse(saved) : [];
  });

  // --- VISION & ANALYSIS STATE ---
  const [visionImage, setVisionImage] = useState(null);
  const [visionAnalysis, setVisionAnalysis] = useState(null);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [visionProfileId, setVisionProfileId] = useState(null);
  const [isSelectingForVision, setIsSelectingForVision] = useState(true);
  
  const [matchImages, setMatchImages] = useState([]);
  const [matchAnalysis, setMatchAnalysis] = useState(null);
  const [isMatchLoading, setIsMatchLoading] = useState(false);
  const [matchProfileId, setMatchProfileId] = useState(null);
  const [isSelectingForMatch, setIsSelectingForMatch] = useState(true);

  const [isUpdateModalOpen, setIsUpdateModalOpen] = useState(false);
  const [activeStylingProfileId, setActiveStylingProfileId] = useState('primary');
  const [isSelectingForStyling, setIsSelectingForStyling] = useState(true);

  const [dailyInsights, setDailyInsights] = useState({ outfitSuggestion: "Neural Engine Online", styleTip: "Processing...", avoidToday: "Processing...", isLoading: false });
  const [chatHistory, setChatHistory] = useState([]);
  const [inputMessage, setInputMessage] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const [searchQuery, setSearchQuery] = useState('');
  const chatEndRef = useRef(null);

  // --- INITIALIZATION ---
  useEffect(() => {
    const initAuth = async () => {
      if (!auth) { setAuthLoading(false); return; }
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Auth init failed:", err);
      }
    };
    initAuth();

    const unsubscribe = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
      setAuthLoading(false);
    });
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    localStorage.setItem('v_stylist_theme_final', isDarkMode ? 'dark' : 'light');
  }, [isDarkMode]);

  useEffect(() => {
    localStorage.setItem('v_profiles_final', JSON.stringify(profiles));
    localStorage.setItem('v_wardrobe_final', JSON.stringify(wardrobe));
    if (user && activeTab === 'dashboard') syncInsights();
  }, [profiles, wardrobe, user, activeTab]);

  useEffect(() => { chatEndRef.current?.scrollIntoView({ behavior: "smooth" }); }, [chatHistory]);

  // --- CORE HANDLERS ---
  const handleGmailAuthAction = async () => {
    if (!auth) { setView('app'); return; }
    try {
      await signInWithPopup(auth, googleProvider);
      setView('app');
    } catch (err) {
      setView('app'); 
    }
  };

  const handleLogout = async () => {
    if (auth) await signOut(auth);
    setUser(null);
    setView('landing');
  };

  const handleVisionUpload = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onloadend = () => {
      setVisionImage(reader.result);
      performVisionAnalysis(reader.result);
    };
    reader.readAsDataURL(file);
  };

  const performVisionAnalysis = async (base64Image) => {
    setIsAnalyzing(true);
    const p = profiles.find(p => p.id === (visionProfileId || 'primary')) || profiles[0];
    const base64Data = base64Image.split(',')[1];
    const prompt = `Analyze physical appearance for luxury styling. User Context: H ${p.height}cm, W ${p.weight}kg. Return JSON ONLY: { "bodyDescription": "visual breakdown string", "bodyType": "Athletic|Pear|Rectangle|Triangle|Oval", "skinTone": "string", "clothingAdvice": "string", "suggestedItems": ["1", "2", "3"] }`;
    try {
      const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${GEMINI_API_KEY}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ contents: [{ parts: [{ text: prompt }, { inlineData: { mimeType: "image/png", data: base64Data } }] }] })
      });
      const data = await res.json();
      const cleanJson = data.candidates[0].content.parts[0].text.replace(/```json|```/g, '').trim();
      setVisionAnalysis(JSON.parse(cleanJson));
      setActiveTab('diagnostic');
    } catch (err) { alert("Analysis failed."); } finally { setIsAnalyzing(false); }
  };

  const handleMatchUpload = async (e) => {
    const files = Array.from(e.target.files).slice(0, 20);
    if (files.length === 0) return;
    setMatchAnalysis(null);
    setIsMatchLoading(true);
    const promises = files.map(file => new Promise((resolve) => {
      const reader = new FileReader();
      reader.onload = () => resolve(reader.result);
      reader.readAsDataURL(file);
    }));
    const images = await Promise.all(promises);
    setMatchImages(images);
    performStyleMatch(images);
  };

  const performStyleMatch = async (images) => {
    const p = profiles.find(p => p.id === (matchProfileId || 'primary')) || profiles[0];
    const imageParts = images.map(img => ({ inlineData: { mimeType: "image/png", data: img.split(',')[1] } }));
    const prompt = `Ignore models. Focus strictly on clothes. User Profile: H ${p.height}cm, W ${p.weight}kg, Body ${p.bodyType}. 
    ANALYSIS REQUIREMENTS:
    1. If 1 image: Suits them? Verdict, Score, Reason.
    2. If 2 images: Compare shirts specifically. Winner?
    3. If 3+: Best Shirt, Best Pant, Best Combo.
    Return JSON ONLY: { "mode": "${images.length === 1 ? 'single' : images.length === 2 ? 'comparison' : 'bulk'}", "verdict": "summary", "bestShirt": { "name": "shirt", "reason": "why" }, "bestPant": { "name": "pant", "reason": "why" }, "bestOutfit": { "name": "combo", "reason": "why" }, "score": 85 }`;
    
    try {
      const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${GEMINI_API_KEY}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ contents: [{ parts: [{ text: prompt }, ...imageParts] }] })
      });
      const data = await res.json();
      const cleanJson = data.candidates[0].content.parts[0].text.replace(/```json|```/g, '').trim();
      setMatchAnalysis(JSON.parse(cleanJson));
    } catch (err) { alert("AI analysis failed."); } finally { setIsMatchLoading(false); }
  };

  const syncInsights = async () => {
    const p = profiles[0];
    setDailyInsights(prev => ({ ...prev, isLoading: true }));
    try {
      const prompt = `You are V-Stylist AI. Based on H: ${p.height}cm, W: ${p.weight}kg, Body: ${p.bodyType}, provide 3 fashion insights. Format: OUTFIT: [theme] TIP: [technique] AVOID: [item]. Under 10 words each.`;
      const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${GEMINI_API_KEY}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
      });
      const data = await res.json();
      const text = data.candidates?.[0]?.content?.parts?.[0]?.text || "";
      setDailyInsights({
        outfitSuggestion: String(text.match(/OUTFIT:\s*(.*)/)?.[1] || "Sharp Crimson Tones."),
        styleTip: String(text.match(/TIP:\s*(.*)/)?.[1] || "Structured shoulder line."),
        avoidToday: String(text.match(/AVOID:\s*(.*)/)?.[1] || "Oversized bulk."),
        isLoading: false
      });
    } catch (e) { setDailyInsights(prev => ({ ...prev, isLoading: false })); }
  };

  const handleSendMessage = async (e) => {
    e.preventDefault();
    if (!inputMessage.trim()) return;
    const msg = inputMessage;
    const p = profiles.find(p => p.id === activeStylingProfileId) || profiles[0];
    setChatHistory(prev => [...prev, { role: 'user', text: msg }]);
    setInputMessage('');
    setIsTyping(true);
    try {
      const prompt = `You are V-Stylist AI. Only fashion advice. Body: ${p.bodyType}, H: ${p.height}cm, W: ${p.weight}kg. Respond professionally to: ${msg}`;
      const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${GEMINI_API_KEY}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
      });
      const data = await res.json();
      setChatHistory(prev => [...prev, { role: 'ai', text: String(data.candidates[0].content.parts[0].text) }]);
    } finally { setIsTyping(false); }
  };

  const handleFinalUpdate = (pid) => {
    setProfiles(profiles.map(p => p.id === pid ? { ...p, bodyType: visionAnalysis.bodyType } : p));
    setIsUpdateModalOpen(false);
    setActiveStylingProfileId(pid);
    setIsSelectingForStyling(false);
    setActiveTab('chat');
    setChatHistory([{ role: 'ai', text: `Diagnostic profile updated. Your ${visionAnalysis.bodyType} frame is calibrated!` }]);
  };

  const saveToWardrobe = (item) => {
    const owner = profiles.find(p => p.id === activeStylingProfileId || p.id === matchProfileId || p.id === 'primary')?.name || 'User';
    setWardrobe([{ id: Date.now(), title: String(item), for: owner, date: new Date().toLocaleDateString() }, ...wardrobe]);
  };

  const themeClasses = {
    bg: isDarkMode ? "bg-black" : "bg-[#fdf6e3]",
    text: isDarkMode ? "text-white" : "text-[#3e2723]",
    card: isDarkMode ? "bg-[#0a0a0a] border-red-600/20" : "bg-[#f5ebd1] border-[#d2b48c]",
    accent: isDarkMode ? "bg-red-600 hover:bg-red-700" : "bg-[#5d4037] hover:bg-[#4e342e]",
    accentText: isDarkMode ? "text-red-500" : "text-[#5d4037]",
    muted: isDarkMode ? "text-slate-500" : "text-[#8d6e63]",
    input: isDarkMode ? "bg-slate-900 border-red-600/10 text-white" : "bg-white border-[#d2b48c] text-[#3e2723]",
    nav: isDarkMode ? "bg-black/80 border-white/5" : "bg-[#fdf6e3]/80 border-[#d2b48c]",
  };

  // --- VIEWS ---
  if (view === 'landing') return (
    <div className={`min-h-screen ${themeClasses.bg} ${themeClasses.text} font-sans flex flex-col transition-all duration-500 overflow-x-hidden relative`}>
      <nav className={`h-24 px-10 flex items-center justify-between fixed top-0 w-full z-[100] ${themeClasses.nav} backdrop-blur-md border-b`}>
        <div className="flex items-center gap-3">
          <div className={`${isDarkMode ? 'bg-red-600 shadow-red-600/20' : 'bg-[#5d4037]'} p-2.5 rounded-xl shadow-2xl transition-all`}>
            <Sparkles size={24} className={isDarkMode ? 'text-white' : 'text-[#fdf6e3]'} />
          </div>
          <span className="text-2xl font-black tracking-tighter uppercase">V-Stylist</span>
        </div>
        <div className="flex items-center gap-8">
          <button onClick={() => setIsDarkMode(!isDarkMode)} className="p-2 opacity-60 hover:opacity-100 transition-all">{isDarkMode ? <Sun size={20} /> : <Moon size={20} />}</button>
          <button onClick={() => setView('login')} className="text-sm font-bold uppercase tracking-widest hover:text-red-600 transition-colors">Login</button>
          <button onClick={() => setView('signup')} className={`${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'} text-white px-8 py-3 rounded-full text-sm font-black shadow-lg uppercase transition-all`}>Sign Up</button>
        </div>
      </nav>

      <main className="mt-24 flex-1 w-full pb-20">
        <section className="max-w-7xl mx-auto px-10 grid lg:grid-cols-2 gap-16 items-center min-h-[80vh]">
          <div className="space-y-10 animate-in slide-in-from-left-8 duration-700">
            <div className={`${isDarkMode ? 'bg-red-600/10 border-red-600/20 text-red-500' : 'bg-[#5d4037]/10 border-[#5d4037]/20 text-[#5d4037]'} inline-flex items-center gap-2 px-5 py-2 rounded-full border`}>
               <span className={`w-2 h-2 rounded-full animate-pulse ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'}`}></span>
               <span className="text-[11px] font-black uppercase tracking-[0.2em]">The Future of Wardrobe Management</span>
            </div>
            <h1 className="text-7xl md:text-[7.5rem] font-black leading-[0.85] tracking-tighter uppercase">STYLE <br/><span className={`text-transparent bg-clip-text ${isDarkMode ? 'bg-gradient-to-r from-red-600 via-red-400 to-white' : 'bg-gradient-to-r from-[#3e2723] to-[#a1887f]'}`}>ANALYTICS</span> <br/>REDEFINED.</h1>
            <p className={`text-xl max-w-lg leading-relaxed font-medium ${themeClasses.muted}`}>AI diagnostics syncing your liked outfits with your physical mass for precision styling.</p>
            <div className="flex flex-col sm:flex-row gap-6 pt-4">
              <button onClick={() => setView('signup')} className={`${isDarkMode ? 'bg-red-600 shadow-red-900/40' : 'bg-[#5d4037] shadow-brown-900/40'} text-white px-12 py-5 rounded-2xl font-black text-xl shadow-2xl hover:scale-105 transition-all flex items-center gap-3`}>Get Started Now <ArrowRight /></button>
              <button onClick={handleGmailAuthAction} className={`bg-transparent border ${isDarkMode ? 'border-red-600/30 text-white' : 'border-[#d2b48c] text-[#3e2723]'} px-12 py-5 rounded-2xl font-black text-xl hover:bg-white/5 transition-all`}>Continue with Google</button>
            </div>
          </div>
          <div className="relative flex justify-center lg:justify-end animate-in zoom-in duration-1000">
            <div className="w-full max-w-[580px] aspect-square bg-white rounded-[5rem] shadow-2xl flex items-center justify-center p-14 relative overflow-hidden">
              <div className="grid grid-cols-2 gap-8 w-full h-full text-[#3e2723]">
                 <div className="space-y-8"><div className="h-[60%] bg-slate-50 rounded-[3rem] flex items-center justify-center shadow-inner group hover:scale-[1.02] transition-all"><Shirt size={100} className="text-red-300" /></div><div className="h-[30%] bg-red-600 rounded-[2.5rem] flex items-center justify-center shadow-2xl"><Sparkles size={56} className="text-white" /></div></div>
                 <div className="space-y-8 pt-12"><div className="h-[35%] bg-black rounded-[2.5rem] flex items-center justify-center shadow-2xl"><Users size={56} className="text-white" /></div><div className="h-[55%] bg-slate-100 rounded-[3rem] flex items-center justify-center shadow-inner group hover:scale-[1.02] transition-all"><Camera size={80} className="text-slate-300" /></div></div>
              </div>
            </div>
          </div>
        </section>

        <section className={`py-32 px-10 ${isDarkMode ? 'bg-[#03081c]' : 'bg-indigo-50/30'}`}>
          <div className="max-w-7xl mx-auto space-y-20">
            <div className="text-center space-y-4 max-w-3xl mx-auto">
              <h2 className={`text-xs font-black uppercase tracking-[0.4em] ${isDarkMode ? 'text-red-500' : 'text-[#5d4037]'}`}>Integrated Intelligence</h2>
              <h3 className="text-5xl md:text-6xl font-black uppercase tracking-tight">The Future is Synchronized.</h3>
            </div>
            <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
              <FeatureCard isDarkMode={isDarkMode} icon={<Scale size={32}/>} title="Silhouette Analysis" desc="We scan your shoulder-to-waist ratio and physical mass for perfect garment draping." />
              <FeatureCard isDarkMode={isDarkMode} icon={<Palette size={32}/>} title="Color Harmony" desc="Detecting skin undertones to recommend palettes that make your natural features pop." />
              <FeatureCard isDarkMode={isDarkMode} icon={<Globe size={32}/>} title="Trend Pulse" desc="Every recommendation is checked against global style shifts, ensuring a timeless look." />
              <FeatureCard isDarkMode={isDarkMode} icon={<ShieldCheck size={32}/>} title="Privacy First" desc="Your biometric data is encrypted and used only for local styling generation." />
              <FeatureCard isDarkMode={isDarkMode} icon={<Layers size={32}/>} title="Wardrobe Vault" desc="Save curated looks to your private vault. Build your ideal digital closet." />
              <FeatureCard isDarkMode={isDarkMode} icon={<Users size={32}/>} title="Multi-Profile" desc="Manage styles for your family or different versions of yourself from one hub." />
            </div>
          </div>
        </section>
      </main>
    </div>
  );

  // --- LOGIN VIEW ---
  if (view === 'login') return (
    <div className={`min-h-screen ${themeClasses.bg} ${themeClasses.text} flex items-center justify-center p-6 transition-all duration-500`}>
      <div className={`${themeClasses.card} border w-full max-w-2xl rounded-[3rem] shadow-2xl overflow-hidden flex flex-col md:flex-row`}>
        <div className={`hidden md:flex md:w-1/3 p-10 flex-col justify-between text-white ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'}`}>
          <Sparkles size={32} />
          <h3 className="text-3xl font-black leading-tight uppercase font-sans">Welcome Back.</h3>
        </div>
        <div className="flex-1 p-12 space-y-8">
          <button onClick={() => setView('landing')} className={`${themeClasses.muted} flex items-center gap-1 text-xs font-black uppercase hover:text-red-600 transition-colors`}><ArrowLeft size={14}/> Back</button>
          <h2 className="text-4xl font-black tracking-tight uppercase">Sign In</h2>
          <div className="space-y-5">
             <button onClick={handleGmailAuthAction} className="w-full bg-slate-100 text-slate-900 py-4 rounded-2xl font-black text-sm uppercase flex items-center justify-center gap-3 hover:bg-slate-200">Google Auth</button>
             <div className="relative py-2"><div className={`absolute inset-0 flex items-center`}><div className={`w-full border-t ${isDarkMode ? 'border-white/5' : 'border-slate-200'}`}></div></div><div className={`relative flex justify-center text-[10px] uppercase font-black ${themeClasses.muted}`}><span className={`${themeClasses.bg} px-4`}>OR EMAIL</span></div></div>
             <div className="space-y-4">
                <input type="email" placeholder="Email Address" className={`w-full px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
                <input type="password" placeholder="Password" className={`w-full px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
             </div>
             <button onClick={() => setView('app')} className={`w-full text-white py-5 rounded-2xl font-black uppercase tracking-widest shadow-xl transition-all ${themeClasses.accent}`}>Log In Portal</button>
          </div>
        </div>
      </div>
    </div>
  );

  // --- SIGNUP VIEW ---
  if (view === 'signup') return (
    <div className={`min-h-screen ${themeClasses.bg} ${themeClasses.text} flex items-center justify-center p-6 transition-all duration-500`}>
      <div className={`${themeClasses.card} border w-full max-w-2xl rounded-[3rem] shadow-2xl overflow-hidden flex flex-col md:flex-row`}>
        <div className={`hidden md:flex md:w-1/3 bg-[#f43f5e] p-10 flex-col justify-between text-white`}>
          <Users size={32} />
          <h3 className="text-3xl font-black leading-tight uppercase font-sans">Join the Hub.</h3>
        </div>
        <div className="flex-1 p-12 space-y-8">
          <button onClick={() => setView('landing')} className={`${themeClasses.muted} flex items-center gap-1 text-xs font-black uppercase hover:text-red-600 transition-colors`}><ArrowLeft size={14}/> Back</button>
          <h2 className="text-4xl font-black tracking-tight uppercase">Create Profile</h2>
          <div className="space-y-5">
             <button onClick={handleGmailAuthAction} className="w-full bg-slate-100 text-slate-900 py-4 rounded-2xl font-black text-sm uppercase flex items-center justify-center gap-3 hover:bg-slate-200 transition-all">Google Register</button>
             <div className="relative py-2"><div className={`absolute inset-0 flex items-center`}><div className={`w-full border-t ${isDarkMode ? 'border-white/5' : 'border-slate-200'}`}></div></div><div className={`relative flex justify-center text-[10px] uppercase font-black ${themeClasses.muted}`}><span className={`${themeClasses.bg} px-4`}>PROFILE DETAILS</span></div></div>
             <div className="space-y-3">
                <input type="text" placeholder="Full Name" className={`w-full px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
                <input type="email" placeholder="Email Address" className={`w-full px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
                <div className="flex gap-4">
                   <input type="number" placeholder="Height" className={`w-1/2 px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
                   <input type="number" placeholder="Weight" className={`w-1/2 px-6 py-4 rounded-2xl outline-none focus:ring-2 focus:ring-red-600 transition-all font-medium ${themeClasses.input}`} />
                </div>
             </div>
             <button onClick={() => setView('app')} className="w-full bg-[#f43f5e] text-white py-5 rounded-2xl font-black uppercase shadow-xl hover:bg-rose-700 transition-all">Launch Dashboard</button>
          </div>
        </div>
      </div>
    </div>
  );

  // --- APP LAYOUT ---
  return (
    <div className={`flex min-h-screen ${themeClasses.bg} ${themeClasses.text} transition-all duration-500 font-sans`}>
      <aside className={`w-72 fixed h-screen p-8 hidden lg:flex flex-col z-50 shadow-2xl transition-all ${isDarkMode ? 'bg-[#050505] border-r border-white/5' : 'bg-[#f5ebd1] border-r border-[#d2b48c]'}`}>
        <div className="flex items-center gap-3 mb-12"><div className={`p-2 rounded-xl ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'} text-white shadow-lg shadow-red-900/40`}><Sparkles size={24}/></div><span className="text-2xl font-black uppercase tracking-tighter">V-Stylist</span></div>
        <nav className="space-y-1.5 flex-1 overflow-y-auto pr-2 custom-scrollbar">
          <SidebarItem icon={<LayoutDashboard size={20}/>} label="Dashboard" active={activeTab === 'dashboard'} onClick={() => setActiveTab('dashboard')} darkMode={isDarkMode} />
          <SidebarItem icon={<Camera size={20}/>} label="AI Vision" active={activeTab === 'vision'} onClick={() => { setActiveTab('vision'); setIsSelectingForVision(true); }} darkMode={isDarkMode} />
          <SidebarItem icon={<ClipboardList size={20}/>} label="Diagnostic" active={activeTab === 'diagnostic'} onClick={() => setActiveTab('diagnostic')} darkMode={isDarkMode} />
          <SidebarItem icon={<Heart size={20}/>} label="Style Match" active={activeTab === 'match'} onClick={() => { setActiveTab('match'); setIsSelectingForMatch(true); }} darkMode={isDarkMode} />
          <SidebarItem icon={<Sparkles size={20}/>} label="AI Stylist" active={activeTab === 'chat'} onClick={() => { setActiveTab('chat'); setIsSelectingForStyling(true); }} darkMode={isDarkMode} />
          <SidebarItem icon={<Shirt size={20}/>} label="Wardrobe" active={activeTab === 'wardrobe'} onClick={() => setActiveTab('wardrobe')} darkMode={isDarkMode} />
          <div className={`pt-6 mt-6 border-t ${isDarkMode ? 'border-red-600/10' : 'border-[#d2b48c]'}`}><SidebarItem icon={<Users size={20}/>} label="Profiles" active={activeTab === 'profile'} onClick={() => setActiveTab('profile')} darkMode={isDarkMode} /></div>
        </nav>
        <button onClick={() => setIsDarkMode(!isDarkMode)} className={`w-full flex items-center justify-center gap-3 py-3 rounded-2xl transition-all font-bold text-xs uppercase tracking-widest ${isDarkMode ? 'bg-white/5 text-slate-400 hover:bg-red-600/20' : 'bg-[#5d4037]/10 text-[#5d4037] hover:bg-[#5d4037]/20'}`}>{isDarkMode ? <Sun size={16} /> : <Moon size={16} />} {isDarkMode ? 'Light' : 'Dark'}</button>
        <button onClick={handleLogout} className="w-full text-red-500 font-black uppercase text-xs p-4 hover:bg-red-600/10 rounded-2xl transition-all">Logout</button>
      </aside>

      <main className="flex-1 lg:ml-72 p-6 md:p-12 pb-32 transition-colors duration-300">
        <div className="max-w-6xl mx-auto">
          {/* Dashboard */}
          {activeTab === 'dashboard' && (
            <div className="space-y-10 animate-in fade-in">
              <header><h2 className="text-5xl font-black uppercase tracking-tight">Dashboard</h2><p className={`text-xs font-black uppercase mt-1 tracking-widest ${themeClasses.muted}`}>System Calibration</p></header>
              <div className="grid md:grid-cols-3 gap-8">
                <div className={`md:col-span-2 ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'} rounded-[3rem] p-12 text-white relative overflow-hidden group shadow-2xl transition-all`}>
                  <Sparkles size={300} className="absolute -right-20 -top-20 opacity-20 group-hover:scale-110 transition-transform duration-1000" />
                  <div className="relative space-y-6">
                    <span className="bg-white/20 px-4 py-1.5 rounded-full text-xs font-black uppercase tracking-widest">Today's Formula</span>
                    <h3 className="text-6xl font-black leading-tight uppercase">{dailyInsights.outfitSuggestion}</h3>
                    <p className="text-lg opacity-80 max-w-sm italic">Synchronized with your body mass.</p>
                    <button onClick={() => setActiveTab('chat')} className="bg-white text-black px-10 py-4 rounded-[1.5rem] font-black text-sm uppercase shadow-2xl transition-all transform hover:scale-105">Start Session</button>
                  </div>
                </div>
                <div className={`${themeClasses.card} border rounded-[3rem] p-10 flex flex-col justify-between shadow-2xl`}>
                  <div className="space-y-8 font-black">
                    <h4 className={`text-[10px] uppercase tracking-[0.2em] ${themeClasses.muted}`}>User Spec</h4>
                    <div className="space-y-4">
                       <div className={`flex justify-between border-b pb-3 ${isDarkMode ? 'border-white/5' : 'border-slate-100'}`}><span>HEIGHT</span><span className="text-xl">{profiles[0].height}cm</span></div>
                       <div className={`flex justify-between border-b pb-3 ${isDarkMode ? 'border-white/5' : 'border-slate-100'}`}><span>WEIGHT</span><span className="text-xl">{profiles[0].weight}kg</span></div>
                       <div className="flex justify-between text-red-600 uppercase"><span>BODY</span><span>{profiles[0].bodyType}</span></div>
                    </div>
                  </div>
                  <button onClick={() => setActiveTab('profile')} className={`w-full mt-10 py-5 rounded-2xl text-white text-[10px] font-black uppercase ${themeClasses.accent}`}>Edit Portal</button>
                </div>
              </div>
            </div>
          )}

          {/* AI Stylist Chat */}
          {activeTab === 'chat' && (
            <div className="space-y-8 animate-in fade-in h-[78vh] flex flex-col">
              {isSelectingForStyling ? (
                <div className="flex-1 flex flex-col items-center justify-center text-center space-y-12">
                  <h2 className="text-7xl font-black uppercase tracking-tighter">Who's styling?</h2>
                  <div className="grid grid-cols-2 md:grid-cols-3 gap-8 max-w-3xl mx-auto">{profiles.map(p => (<button key={p.id} onClick={() => { setActiveStylingProfileId(p.id); setIsSelectingForStyling(false); setChatHistory([]); }} className={`${themeClasses.card} border-2 border-transparent p-12 rounded-[4rem] hover:border-red-600 transition-all group shadow-xl`}><div className={`w-24 h-24 rounded-3xl flex items-center justify-center text-4xl font-black transition-all mb-6 mx-auto ${isDarkMode ? 'bg-slate-800 group-hover:bg-red-600' : 'bg-white group-hover:bg-[#5d4037] group-hover:text-white'}`}>{p.name.charAt(0)}</div><span className="font-black uppercase text-sm tracking-widest">{p.name}</span></button>))}</div>
                </div>
              ) : (
                <div className={`${themeClasses.card} border rounded-[4rem] flex-1 flex flex-col overflow-hidden shadow-2xl`}>
                   <div className={`p-10 border-b ${isDarkMode ? 'border-white/5' : 'border-[#d2b48c]'} flex items-center justify-between`}>
                     <div className="flex items-center gap-6">
                       <button onClick={() => setIsSelectingForStyling(true)} className={`p-3 rounded-2xl transition-all ${isDarkMode ? 'hover:bg-white/5' : 'hover:bg-black/5'}`}><ArrowLeft/></button>
                       <div><h3 className="font-black uppercase tracking-[0.2em] text-sm font-sans">AI Stylist</h3><p className={`font-black text-xs uppercase tracking-widest mt-1 ${themeClasses.accentText}`}>FOR {profiles.find(p => p.id === activeStylingProfileId)?.name}</p></div>
                     </div>
                   </div>
                   <div className="flex-1 overflow-y-auto p-10 space-y-8 custom-scrollbar">
                     {chatHistory.map((m, i) => (<div key={i} className={`flex ${m.role === 'user' ? 'justify-end' : 'justify-start'}`}><div className={`p-8 rounded-[2.5rem] max-w-[75%] text-lg font-medium leading-relaxed font-sans shadow-xl ${m.role === 'user' ? (isDarkMode ? 'bg-red-600 text-white shadow-red-900/20' : 'bg-[#5d4037] text-white shadow-brown-900/40') : (isDarkMode ? 'bg-[#0f172a] text-slate-200 border border-white/5 shadow-inner' : 'bg-white text-[#3e2723] border border-[#d2b48c]')}`}>{m.text}{m.role === 'ai' && <button onClick={() => saveToWardrobe(m.text)} className={`block mt-4 text-[10px] font-black uppercase ${isDarkMode ? 'text-red-400 hover:text-red-500' : 'text-[#8d6e63] hover:text-[#3e2723]'} transition-colors`}>Tag to Vault</button>}</div></div>))}
                     {isTyping && <div className={`text-xs font-black animate-pulse uppercase tracking-[0.3em] ml-4 ${themeClasses.accentText}`}>Consulting AI...</div>}<div ref={chatEndRef} />
                   </div>
                   <form onSubmit={handleSendMessage} className={`p-8 border-t ${isDarkMode ? 'border-white/5' : 'border-[#d2b48c]'} flex gap-6`}><input type="text" value={inputMessage} onChange={e => setInputMessage(e.target.value)} placeholder="Dress me for an event..." className={`flex-1 p-8 rounded-[2.5rem] outline-none font-bold text-xl transition-all ${themeClasses.input} focus:ring-4 focus:ring-red-600/20 shadow-inner`} /><button className={`${themeClasses.accent} text-white p-8 rounded-[2.5rem] shadow-2xl transition-all hover:scale-105`}><Send size={32}/></button></form>
                </div>
              )}
            </div>
          )}

          {/* Wardrobe */}
          {activeTab === 'wardrobe' && (
            <div className="space-y-10 animate-in fade-in">
              <header className="flex flex-col md:flex-row justify-between items-center gap-6"><div><h2 className="text-5xl font-black uppercase tracking-tight">Wardrobe</h2><p className={`text-xs font-black uppercase mt-1 tracking-widest ${themeClasses.muted}`}>Saved History</p></div><div className="relative w-full md:w-96"><Search className="absolute left-6 top-1/2 -translate-y-1/2 text-slate-500" size={22} /><input type="text" value={searchQuery} onChange={(e) => setSearchQuery(e.target.value)} placeholder="Search vault..." className={`w-full pl-16 pr-8 py-5 border rounded-[2rem] font-black text-lg outline-none transition-all ${themeClasses.input}`} /></div></header>
              <div className="grid gap-6">{(wardrobe || []).length === 0 ? (<div className={`${themeClasses.card} border-2 border-dashed p-40 rounded-[4rem] text-center opacity-30`}><Shirt size={80} className="mx-auto mb-6"/><p className="font-black uppercase tracking-[0.3em]">Gallery Empty</p></div>) : (wardrobe.filter(w => w.title.toLowerCase().includes(searchQuery.toLowerCase())).map(w => (<div key={w.id} className={`${themeClasses.card} border p-10 rounded-[4rem] flex justify-between items-center hover:border-red-600 transition-all shadow-xl group duration-500`}><div className="flex gap-8 items-center"><div className={`${isDarkMode ? 'bg-red-600 shadow-red-900/40' : 'bg-[#5d4037] shadow-brown-900/40'} p-8 rounded-[2.5rem] text-white shadow-2xl group-hover:rotate-6 transition-transform`}><Shirt size={48}/></div><div><p className="font-black uppercase text-2xl tracking-tighter leading-none mb-3 font-sans">{w.title}</p><div className="flex items-center gap-4"><span className={`${isDarkMode ? 'bg-red-600/10 text-red-500' : 'bg-[#5d4037]/10 text-[#5d4037]'} px-5 py-2 rounded-full text-[11px] font-black uppercase tracking-widest`}>FOR {w.for}</span><span className={`text-[11px] font-bold uppercase ${themeClasses.muted}`}>{w.date}</span></div></div></div><button onClick={() => setWardrobe(wardrobe.filter(i => i.id !== w.id))} className="text-red-500 hover:text-red-700 p-6 transition-all transform hover:scale-110"><Trash2 size={32}/></button></div>)))}</div>
            </div>
          )}

          {/* Vision */}
          {activeTab === 'vision' && (
            <div className="space-y-10 animate-in fade-in">
              <header><h2 className="text-5xl font-black uppercase tracking-tight">Silhouette Analysis</h2></header>
              {!isAnalyzing ? (
                <div className={`${themeClasses.card} border-2 border-dashed rounded-[4rem] p-40 text-center group hover:border-red-600 transition-all`}>
                  <input type="file" accept="image/*" className="hidden" id="v-up-new-2" onChange={handleVisionUpload} />
                  <label htmlFor="v-up-new-2" className="cursor-pointer flex flex-col items-center">
                    <div className={`w-24 h-24 ${themeClasses.accent} text-white rounded-3xl flex items-center justify-center mb-6 shadow-2xl group-hover:rotate-6 transition-all`}><Camera size={48}/></div>
                    <h3 className="text-2xl font-black uppercase">Capture Pose</h3>
                    <p className={`mt-3 text-sm font-bold tracking-widest ${themeClasses.muted}`}>Syncing visuals with height/weight mass.</p>
                  </label>
                </div>
              ) : (
                <div className="flex flex-col items-center justify-center py-40 space-y-8 text-center">
                   <Loader2 size={100} className="animate-spin text-red-600 mb-6"/>
                   <h2 className="text-4xl font-black uppercase animate-pulse">Reading Frame...</h2>
                </div>
              )}
            </div>
          )}

          {/* Diagnostic */}
          {activeTab === 'diagnostic' && (
            <div className="space-y-10 animate-in fade-in pb-20">
              <header className="flex justify-between items-center"><h2 className="text-5xl font-black uppercase tracking-tight">Diagnostic</h2><button onClick={() => setActiveTab('vision')} className="text-red-600 font-black uppercase text-xs tracking-widest">New Scan</button></header>
              <div className="grid lg:grid-cols-2 gap-12">
                <div className={`${themeClasses.card} border rounded-[3rem] overflow-hidden p-6 shadow-2xl transition-transform hover:scale-[1.01] duration-500`}><img src={visionImage} className="w-full h-[500px] object-cover rounded-[3rem]" /></div>
                <div className="space-y-8">
                  <div className={`${themeClasses.card} border p-12 rounded-[4rem] space-y-12 shadow-2xl`}>
                     <section className="space-y-4"><h4 className="text-red-500 font-black text-xs uppercase tracking-[0.3em] flex items-center gap-3"><Zap size={18}/> Analysis</h4><p className="text-lg font-medium leading-relaxed opacity-90">{visionAnalysis?.bodyDescription || "Processing..."}</p></section>
                     <section className="space-y-4"><h4 className="text-red-500 font-black text-xs uppercase tracking-[0.3em] flex items-center gap-3"><Scale size={18}/> Frame Guide</h4><p className="text-lg font-medium leading-relaxed opacity-90">{visionAnalysis?.clothingAdvice || "Processing..."}</p></section>
                  </div>
                  <button onClick={() => setIsUpdateModalOpen(true)} className={`w-full text-white p-10 rounded-[3.5rem] font-black uppercase tracking-widest text-xl shadow-2xl transition-all transform hover:scale-105 ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'}`}>Sync Proportions</button>
                </div>
              </div>
            </div>
          )}

          {/* Style Match */}
          {activeTab === 'match' && (
            <div className="space-y-10 animate-in fade-in pb-20">
              <header><h2 className="text-5xl font-black uppercase tracking-tight">Style Match</h2></header>
              {isSelectingForMatch && profiles.length > 1 ? (
                 <div className="py-20 text-center space-y-12">
                    <h2 className="text-6xl font-black uppercase tracking-tighter">Who is this for?</h2>
                    <div className="grid grid-cols-2 md:grid-cols-3 gap-8 max-w-3xl mx-auto">{profiles.map(p => (<button key={p.id} onClick={() => { setMatchProfileId(p.id); setIsSelectingForMatch(false); }} className={`${themeClasses.card} border-2 border-transparent p-12 rounded-[4rem] hover:border-red-600 transition-all group shadow-xl`}><div className={`w-24 h-24 rounded-3xl flex items-center justify-center text-4xl font-black transition-all mb-6 mx-auto ${isDarkMode ? 'bg-slate-800 group-hover:bg-red-600' : 'bg-white group-hover:bg-[#5d4037] group-hover:text-white'}`}>{p.name.charAt(0)}</div><span className="font-black uppercase text-sm">{p.name}</span></button>))}</div>
                 </div>
              ) : (
                isMatchLoading ? (
                  <div className="flex flex-col items-center justify-center py-40 space-y-8 text-center animate-in zoom-in">
                    <Loader2 size={120} className="animate-spin text-red-600 mb-6"/><h2 className="text-4xl font-black uppercase animate-pulse">Sorting Closet...</h2>
                  </div>
                ) : !matchAnalysis ? (
                  <div className={`${themeClasses.card} border-2 border-dashed rounded-[4rem] p-40 text-center group hover:border-red-600 transition-all`}>
                    <input type="file" accept="image/*" multiple className="hidden" id="match-up-bulk-3" onChange={handleMatchUpload} />
                    <label htmlFor="match-up-bulk-3" className="cursor-pointer flex flex-col items-center">
                       <div className={`w-32 h-32 text-white rounded-[3rem] flex items-center justify-center shadow-2xl group-hover:rotate-6 transition-all mb-10 ${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'}`}><ImageIcon size={56}/></div>
                       <h3 className="text-3xl font-black uppercase tracking-tighter">Upload liked outfits</h3>
                       <p className={`mt-4 text-sm font-bold uppercase tracking-widest max-w-md ${themeClasses.muted}`}>Drop screenshots. We focus on the clothes and analyze them against your silhouette.</p>
                    </label>
                  </div>
                ) : (
                  <div className="space-y-12 animate-in slide-in-from-bottom-8">
                     <div className="grid lg:grid-cols-3 gap-8">
                        <div className={`${themeClasses.card} border p-10 rounded-[3.5rem] space-y-6 shadow-2xl relative overflow-hidden`}>
                           <h4 className="text-xs font-black uppercase text-red-600 tracking-[0.2em]">Shirt Pick</h4>
                           <p className="text-2xl font-black uppercase leading-tight">{matchAnalysis.bestShirt.name}</p>
                           <p className={`text-sm font-medium opacity-80 leading-relaxed font-sans ${themeClasses.muted}`}>"{matchAnalysis.bestShirt.reason}"</p>
                           <button onClick={() => saveToWardrobe(matchAnalysis.bestShirt.name)} className="text-[10px] font-black uppercase text-red-600 hover:underline">Tag</button>
                        </div>
                        <div className={`${themeClasses.card} border p-10 rounded-[3.5rem] space-y-6 shadow-2xl relative overflow-hidden`}>
                           <h4 className="text-xs font-black uppercase text-red-600 tracking-[0.2em]">Pant Pick</h4>
                           <p className="text-2xl font-black uppercase leading-tight">{matchAnalysis.bestPant.name}</p>
                           <p className={`text-sm font-medium opacity-80 leading-relaxed font-sans ${themeClasses.muted}`}>"{matchAnalysis.bestPant.reason}"</p>
                           <button onClick={() => saveToWardrobe(matchAnalysis.bestPant.name)} className="text-[10px] font-black uppercase text-red-600 hover:underline">Tag</button>
                        </div>
                        <div className={`${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'} text-white p-10 rounded-[3.5rem] space-y-6 shadow-2xl relative overflow-hidden`}>
                           <Zap size={32} className="opacity-40" />
                           <h4 className="text-xs font-black uppercase opacity-60 tracking-[0.2em]">Full Set</h4>
                           <p className="text-2xl font-black uppercase leading-tight">{matchAnalysis.bestOutfit.name}</p>
                           <p className="text-sm font-medium opacity-90 leading-relaxed italic">"{matchAnalysis.bestOutfit.reason}"</p>
                           <button onClick={() => saveToWardrobe(matchAnalysis.bestOutfit.name)} className="text-[10px] font-black uppercase text-white hover:underline">Tag</button>
                        </div>
                     </div>
                     <div className="flex justify-end gap-4"><button onClick={() => { setMatchAnalysis(null); setMatchImages([]); }} className={`px-10 py-5 rounded-2xl font-black uppercase text-xs border ${isDarkMode ? 'border-white/10' : 'border-[#d2b48c]'}`}>Retry</button></div>
                  </div>
                )
              )}
            </div>
          )}

          {/* Profiles */}
          {activeTab === 'profile' && (
            <div className="space-y-10 animate-in fade-in">
              <header className="flex justify-between items-center"><h2 className="text-5xl font-black uppercase tracking-tight">Profiles</h2><button onClick={() => setProfiles([...profiles, { id: Date.now().toString(), name: `User ${profiles.length + 1}`, height: '175', weight: '70', bodyType: 'Athletic', faceShape: 'Oval' }])} className={`${themeClasses.accent} text-white px-10 py-4 rounded-3xl font-black uppercase text-xs shadow-xl`}>Add Profile</button></header>
              <div className="grid md:grid-cols-2 gap-8">{profiles.map(p => (<div key={p.id} className={`${themeClasses.card} border p-12 rounded-[4rem] relative shadow-lg transition-all duration-300`}><div className="flex items-center gap-6 mb-10"><div className={`${isDarkMode ? 'bg-red-600' : 'bg-[#5d4037]'} w-16 h-16 rounded-2xl flex items-center justify-center font-black text-3xl shadow-inner text-white`}>{p.name.charAt(0)}</div><input value={p.name} onChange={(e) => setProfiles(profiles.map(pr => pr.id === p.id ? {...pr, name: e.target.value} : pr))} className="bg-transparent font-black text-3xl outline-none w-full focus:text-red-600 tracking-tighter uppercase" />{p.id !== 'primary' && <button onClick={() => setProfiles(profiles.filter(pr => pr.id !== p.id))} className="text-red-500 hover:text-red-700 transition-colors"><Trash2 size={24}/></button>}</div><div className="grid grid-cols-2 gap-8"><div><label className={`text-[11px] font-black opacity-30 block mb-3 uppercase tracking-widest`}>HEIGHT (CM)</label><input type="number" value={p.height} onChange={(e) => setProfiles(profiles.map(pr => pr.id === p.id ? {...pr, height: e.target.value} : pr))} className={`w-full p-5 rounded-2xl outline-none font-black text-xl transition-all ${themeClasses.input}`} /></div><div><label className={`text-[11px] font-black opacity-30 block mb-3 uppercase tracking-widest`}>WEIGHT (KG)</label><input type="number" value={p.weight} onChange={(e) => setProfiles(profiles.map(pr => pr.id === p.id ? {...pr, weight: e.target.value} : pr))} className={`w-full p-5 rounded-2xl outline-none font-black text-xl transition-all ${themeClasses.input}`} /></div></div></div>))}</div>
            </div>
          )}
        </div>
      </main>

      {/* MODAL SYNC */}
      {isUpdateModalOpen && (
        <div className="fixed inset-0 z-[200] bg-black/95 backdrop-blur-2xl flex items-center justify-center p-6 animate-in fade-in duration-300">
           <div className={`${themeClasses.card} border w-full max-w-lg p-12 rounded-[4rem] shadow-2xl space-y-10 animate-in zoom-in duration-500`}>
             <div className={`flex justify-between items-center border-b pb-8 ${isDarkMode ? 'border-white/5' : 'border-[#d2b48c]'}`}><div className="flex items-center gap-3"><Zap className="text-red-600"/><h3 className={`text-3xl font-black uppercase tracking-tighter ${themeClasses.text}`}>Sync Diagnostic</h3></div><button onClick={() => setIsUpdateModalOpen(false)} className={`p-3 rounded-full transition-all text-red-600 hover:bg-white/5`}><X size={28}/></button></div>
             <p className={`text-lg font-medium leading-relaxed tracking-tight italic text-center ${themeClasses.muted}`}>Apply the <span className="text-red-600 font-black">'{visionAnalysis?.bodyType || "detected"}'</span> analysis to a profile.</p>
             <div className="space-y-4 max-h-[400px] overflow-y-auto pr-4 custom-scrollbar">
               {profiles.map(p => (
                 <button key={p.id} onClick={() => handleFinalUpdate(p.id)} className={`w-full flex items-center justify-between p-8 rounded-[2.5rem] border transition-all group shadow-lg ${isDarkMode ? 'border-white/5 bg-white/5 hover:bg-red-600 hover:border-red-600' : 'border-[#d2b48c] bg-white/5 hover:bg-[#5d4037] hover:text-white'}`}>
                    <div className="flex items-center gap-6">
                      <div className={`w-16 h-16 rounded-3xl flex items-center justify-center font-black text-2xl group-hover:bg-white transition-all shadow-xl ${isDarkMode ? 'bg-slate-800 group-hover:text-red-600' : 'bg-[#fdf6e3] group-hover:text-[#5d4037]'}`}>{p.name.charAt(0)}</div>
                      <div className="text-left"><p className={`font-black uppercase text-lg group-hover:text-white leading-none mb-1 ${themeClasses.text}`}>{p.name}</p><p className={`text-[11px] font-bold uppercase ${themeClasses.muted} group-hover:text-white/70`}>{p.bodyType} Profile</p></div>
                    </div>
                    <ChevronRight size={24} className="opacity-40 group-hover:opacity-100 group-hover:translate-x-2 transition-all" />
                 </button>
               ))}
             </div>
           </div>
        </div>
      )}
      
      <style>{`
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: ${isDarkMode ? '#dc2626' : '#5d4037'}; border-radius: 10px; }
      `}</style>
    </div>
  );
};

export default App;
