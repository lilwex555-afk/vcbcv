import React, { useState, useEffect, useRef } from 'react';
import { 
  Home, 
  List, 
  CheckSquare, 
  Calendar as CalendarIcon, 
  Film, 
  LineChart,
  CheckCircle,
  Circle,
  AlertCircle,
  Clock,
  Zap,
  Sparkles,
  Loader2,
  AlertTriangle,
  MessageSquare,
  Send,
  ArrowUp,
  ArrowDown,
  User,
  Briefcase,
  Music,
  Upload,
  Folder,
  FileText,
  Camera,
  X,
  Plus,
  Play
} from 'lucide-react';

// --- BAZA DANYCH "ODWOŁALI LOTY" ---
const initialTracks = [
  { id: 1, title: 'CIEMNY LAS', type: 'Klip', status: 'W trakcie', release: 'M1', details: 'Ab Maj / 86 BPM', files: '✔ Są', audioUrl: null },
  { id: 2, title: 'ODWOŁALI LOTY (PROLOG)', type: 'Visualizer', status: 'Mix Gotowy', release: 'Start', details: 'B Maj / 130 BPM', files: '✔ Są', audioUrl: null },
  { id: 3, title: 'DAJ MI DZIEŃ (NA TROPIE)', type: 'Audio', status: 'Do zrobienia', release: 'TBA', details: 'F# Maj / 137 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 4, title: 'NEW DAY ft. Marcin', type: 'Klip VHS', status: 'Do mixu', release: 'M3', details: 'G Maj / 138 BPM', files: '✔ Są', audioUrl: null },
  { id: 5, title: 'BIG MOVES ft. Ohmygosha', type: 'Visualizer', status: 'Do zrobienia', release: 'M3', details: 'Trap Brag', files: '❌ Brakuje', audioUrl: null },
  { id: 6, title: 'NIE JESTEM LATE BEZ AZZFITA', type: 'Visualizer', status: 'Do zrobienia', release: 'M2', details: 'D Min / 140 BPM', files: '✔ Są', audioUrl: null },
  { id: 7, title: 'ODWOŁALI LOTY 4', type: 'Klip', status: 'Do mixu', release: 'M5', details: 'D Min / 154 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 8, title: 'FEELING MOJŻESZA', type: 'Klip', status: 'Do mixu', release: 'M4', details: 'C# Min / 142 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 9, title: '10 PUNKTÓW W SKALI APGARA', type: 'Klip', status: 'Preprodukcja', release: 'M2', details: 'C# Min / 154 BPM', files: '✔ Są', audioUrl: null },
  { id: 10, title: 'TAKI SAM MAŁOLAT', type: 'Klip', status: 'Do mixu', release: 'M6', details: 'B Min / 136 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 11, title: '1836 (CAŁY ZESPÓŁ)', type: 'Audio', status: 'Nagrane', release: 'TBA', details: 'Anthem', files: '✔ Są', audioUrl: null },
  { id: 12, title: 'CO SOBOTĘ', type: 'Audio', status: 'Do mixu', release: 'TBA', details: 'Eb Maj / 147 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 13, title: 'JAZZ CANTRY', type: 'Audio', status: 'Do zrobienia', release: 'M5', details: 'D Min / 143 BPM', files: '❌ Brakuje', audioUrl: null },
  { id: 14, title: 'SKIT – CO SOBOTĘ', type: 'Skit', status: 'Do zrobienia', release: 'TBA', details: 'Same Sople', files: '❌ Brakuje', audioUrl: null },
  { id: 15, title: 'SKIT – PŁACZĄCE ANIOŁY', type: 'Skit', status: 'Do zrobienia', release: 'TBA', details: 'C# Min / 160 BPM', files: '✔ Są', audioUrl: null },
  { id: 16, title: 'SKIT – RYDWAN SWAGU', type: 'Animacja', status: 'Do zrobienia', release: 'M4', details: 'D Min / 145 BPM', files: '✔ Są', audioUrl: null },
  { id: 17, title: 'SKIT – ZROBIĆ Z TEGO UŁA', type: 'Skit', status: 'Do zrobienia', release: 'TBA', details: 'D Min / 140 BPM', files: '✔ Są', audioUrl: null },
];

const initialTasks = [
  { id: 1, assignee: 'Wex', category: 'Montaż', title: 'Start montażu "Ciemny Las" (wózek, mgła)', status: 'W trakcie', deadline: '2026-03-01', priority: 'Wysoki' },
  { id: 2, assignee: 'Wex', category: 'Audio', title: 'Start Mix/Master "10 Punktów w Skali Apgara"', status: 'Do zrobienia', deadline: '2026-03-01', priority: 'Średni' },
  { id: 3, assignee: 'Menedżer', category: 'Content', title: 'Rozpisać content plan na start kampanii', status: 'Gotowe', deadline: '2026-03-01', priority: 'Wysoki' },
  { id: 4, assignee: 'Wex', category: 'Montaż', title: 'Finalizacja Klipu "Ciemny Las" (kolor)', status: 'Do zrobienia', deadline: '2026-03-05', priority: 'Wysoki' },
  { id: 5, assignee: 'Menedżer', category: 'Dystrybucja', title: 'Upload "Ciemny Las" do Dystrybutora', status: 'Do zrobienia', deadline: '2026-03-08', priority: 'Wysoki' },
];

const seasonRoadmap = [
  { month: 'MIESIĄC 1: START ŚWIATA', title: 'CIEMNY LAS', desc: 'Klip fabularny (las, mgła, wózek). Zbudowanie klimatu i wdrożenie Smoke Wanderera.', status: 'W trakcie' },
  { month: 'MIESIĄC 2: PĘKNIĘCIE', title: '10 PUNKTÓW W SKALI APGARA', desc: 'Klip surowy, szpitalne światło. Mocne przebłyski twarzy.', status: 'Preprodukcja' },
  { month: 'MIESIĄC 3: KONTRAST', title: 'NEW DAY ft. Marcin', desc: 'Jaśniejszy klip, VHS, ruch, miasto. Pierwszy moment nadziei.', status: 'Planowanie' },
  { month: 'MIESIĄC 4: CHAOS', title: 'FEELING MOJŻESZA', desc: 'Burza, elektryzujące włosy, morphing. Ty i Smoke się mieszacie.', status: 'Planowanie' },
  { month: 'MIESIĄC 5: PRZED FINAŁEM', title: 'JAZZ CANTRY / OL 4', desc: 'Bardziej performance, mniej symbolu, więcej realności.', status: 'Planowanie' },
  { month: 'MIESIĄC 6: FINAŁ', title: 'TAKI SAM MAŁOLAT', desc: 'Integracja Smoke + Ty. Scena lotniska, ostatni samolot.', status: 'Finał' },
];

const initialDocs = [
  { id: 1, type: 'image', title: 'CD Front (Wizualizacja)', url: 'https://images.unsplash.com/photo-1620054705051-93e002a28178?q=80&w=600&auto=format&fit=crop' },
  { id: 2, type: 'image', title: 'CD Tył v2', url: 'https://images.unsplash.com/photo-1614613535308-eb5fbd3d2c17?q=80&w=600&auto=format&fit=crop' },
  { id: 3, type: 'image', title: 'CD Środek v1', url: 'https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=600&auto=format&fit=crop' },
];

export default function App() {
  const [activeTab, setActiveTab] = useState('aktualnosci');
  const [tasks, setTasks] = useState(initialTasks);
  const [tracks, setTracks] = useState(initialTracks);
  const [docs, setDocs] = useState(initialDocs);
  
  const [dashboardRole, setDashboardRole] = useState('Wex');

  const [aiTaskSuggestions, setAiTaskSuggestions] = useState({});
  const [generatingTask, setGeneratingTask] = useState({});
  const [aiPromoPlans, setAiPromoPlans] = useState({});
  const [generatingPromo, setGeneratingPromo] = useState({});

  const [isChatOpen, setIsChatOpen] = useState(false);
  const [chatHistory, setChatHistory] = useState([{ role: 'model', text: 'Cześć! Jestem Twoim asystentem AI. Powiedz, co zaktualizować (np. "Zmień status montażu Ciemnego Lasu na Gotowe").' }]);
  const [chatInput, setChatInput] = useState('');
  const [isChatLoading, setIsChatLoading] = useState(false);
  const chatEndRef = useRef(null);

  const [newDocUrl, setNewDocUrl] = useState('');

  useEffect(() => {
    if (isChatOpen && chatEndRef.current) {
      chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
    }
  }, [chatHistory, isChatOpen]);

  const getCurrentWeekDays = () => {
    const today = new Date();
    const dayOfWeek = today.getDay() === 0 ? 6 : today.getDay() - 1; 
    const monday = new Date(today);
    monday.setDate(today.getDate() - dayOfWeek);

    const week = [];
    const daysNames = ['Pon', 'Wt', 'Śr', 'Czw', 'Pt', 'Sob', 'Niedz'];
    for (let i = 0; i < 7; i++) {
      const date = new Date(monday);
      date.setDate(monday.getDate() + i);
      week.push({
        name: daysNames[i],
        day: date.getDate(),
        month: date.getMonth() + 1,
        isToday: date.toDateString() === today.toDateString()
      });
    }
    return week;
  };
  const weekDays = getCurrentWeekDays();

  const generateText = async (prompt) => {
    const apiKey = "";
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

    const attemptCall = async (retries = 5, delay = 1000) => {
      try {
        const response = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{ parts: [{ text: prompt }] }],
            systemInstruction: { 
              parts: [{ text: "Jesteś asystentem AI menadżera muzycznego i artysty (Wex) dla projektu 'ODWOŁALI LOTY'. Odpowiadaj krótko, w punktach. Maksymalnie konkretne, bezlitosne podejście operacyjne." }] 
            }
          })
        });
        if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
        const data = await response.json();
        return data.candidates?.[0]?.content?.parts?.[0]?.text || "Brak odpowiedzi.";
      } catch (error) {
        if (retries > 0) {
          await new Promise(resolve => setTimeout(resolve, delay));
          return attemptCall(retries - 1, delay * 2);
        }
        throw error;
      }
    };
    return attemptCall();
  };

  const handleBreakdownTask = async (task) => {
    setGeneratingTask(prev => ({ ...prev, [task.id]: true }));
    try {
      const prompt = `Podziel to zadanie na 3 małe, konkretne kroki operacyjne (bullet points): "${task.title}". Bądź zwięzły, osadź to w realiach budżetowej pracy indie.`;
      const result = await generateText(prompt);
      setAiTaskSuggestions(prev => ({ ...prev, [task.id]: result }));
    } catch (error) {
      setAiTaskSuggestions(prev => ({ ...prev, [task.id]: "Błąd generowania. Spróbuj ponownie." }));
    } finally {
      setGeneratingTask(prev => ({ ...prev, [task.id]: false }));
    }
  };

  const handleGeneratePromo = async (monthData, idx) => {
    setGeneratingPromo(prev => ({ ...prev, [idx]: true }));
    try {
      const prompt = `Wymyśl 3 tanie, partyzanckie pomysły na promocję (social media/TikTok/real world) dla etapu: "${monthData.month}" i utworu "${monthData.title}". Format: Nazwa pomysłu - krótkie wyjaśnienie.`;
      const result = await generateText(prompt);
      setAiPromoPlans(prev => ({ ...prev, [idx]: result }));
    } catch (error) {
      setAiPromoPlans(prev => ({ ...prev, [idx]: "Błąd generowania. Spróbuj ponownie." }));
    } finally {
      setGeneratingPromo(prev => ({ ...prev, [idx]: false }));
    }
  };

  const toggleTaskStatus = (id) => {
    setTasks(tasks.map(t => {
      if (t.id === id) {
        const nextStatus = t.status === 'Do zrobienia' ? 'W trakcie' : t.status === 'W trakcie' ? 'Gotowe' : 'Do zrobienia';
        return { ...t, status: nextStatus };
      }
      return t;
    }));
  };

  const handleTrackChange = (id, field, value) => {
    setTracks(tracks.map(t => t.id === id ? { ...t, [field]: value } : t));
  };

  const handleAudioUpload = (id, e) => {
    const file = e.target.files[0];
    if (file) {
      const url = URL.createObjectURL(file);
      setTracks(tracks.map(t => t.id === id ? { ...t, audioUrl: url } : t));
    }
  };

  const moveTrack = (index, direction) => {
    if (direction === 'up' && index > 0) {
      const newTracks = [...tracks];
      [newTracks[index - 1], newTracks[index]] = [newTracks[index], newTracks[index - 1]];
      setTracks(newTracks);
    } else if (direction === 'down' && index < tracks.length - 1) {
      const newTracks = [...tracks];
      [newTracks[index + 1], newTracks[index]] = [newTracks[index], newTracks[index + 1]];
      setTracks(newTracks);
    }
  };

  const handleAddDocument = (e) => {
    e.preventDefault();
    if (!newDocUrl.trim()) return;
    
    let finalUrl = newDocUrl;
    if (finalUrl.includes('docs.google.com/document') && finalUrl.includes('/edit')) {
      finalUrl = finalUrl.replace(/\/edit.*$/, '/preview');
    }

    const newDoc = {
      id: Date.now(),
      type: 'doc',
      title: 'Nowy Dokument ' + (docs.length + 1),
      url: finalUrl
    };
    setDocs([newDoc, ...docs]);
    setNewDocUrl('');
  };

  const getStatusColor = (status) => {
    if (!status) return 'text-neutral-400 bg-neutral-500/10 border-neutral-500/20';
    if (status.includes('Gotowe') || status.includes('Nagrane') || status.includes('✔')) return 'text-purple-400 bg-purple-500/10 border-purple-500/20';
    if (status.includes('W trakcie') || status.includes('Preprodukcja')) return 'text-fuchsia-400 bg-fuchsia-500/10 border-fuchsia-500/20';
    if (status.includes('Brak') || status.includes('❌')) return 'text-red-500 bg-red-500/10 border-red-500/20';
    return 'text-neutral-400 bg-neutral-500/10 border-neutral-500/20';
  };

  const getPriorityIcon = (priority) => {
    if (priority === 'Wysoki') return <Zap size={14} className="text-red-500 inline mr-1" />;
    if (priority === 'Średni') return <AlertCircle size={14} className="text-fuchsia-500 inline mr-1" />;
    return <Circle size={14} className="text-neutral-500 inline mr-1" />;
  };

  const handleSendMessage = async (e) => {
    e?.preventDefault();
    if (!chatInput.trim()) return;

    const userMsg = { role: 'user', text: chatInput };
    setChatHistory(prev => [...prev, userMsg]);
    setChatInput('');
    setIsChatLoading(true);

    try {
      const apiKey = "";
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

      const systemPrompt = `Jesteś głównym Asystentem AI ds. zarządzania projektem 'ODWOŁALI LOTY' (Smoke Wanderer). Masz moc modyfikowania dashboardu.
Oto obecny stan:
ZADANIA: ${JSON.stringify(tasks)}
TRACKI: ${JSON.stringify(tracks)}

ZASADY ZMIANY DANYCH:
Jeśli użytkownik chce dodać/zmienić zadanie lub status utworu, MUSISZ dołączyć blok JSON (dokładnie w takich znacznikach \`\`\`json i \`\`\`). Format:
\`\`\`json
[
  { "action": "ADD_TASK", "payload": { "assignee": "Wex" | "Menedżer", "category": "Kategoria", "title": "Tytuł zadania", "deadline": "YYYY-MM-DD", "priority": "Wysoki" | "Średni" | "Niski", "status": "Do zrobienia" | "W trakcie" | "Gotowe" } },
  { "action": "UPDATE_TASK", "payload": { "id": ID_ZADANIA, "status": "Gotowe", "priority": "Wysoki" } },
  { "action": "UPDATE_TRACK", "payload": { "id": ID_UTWORU, "status": "Nowy status", "files": "✔ Są" | "❌ Brakuje" } }
]
\`\`\`
Zawsze poza JSONem napisz krótko i po polsku, co zrobiłeś.`;

      const historyForApi = chatHistory.map(m => ({
        role: m.role,
        parts: [{ text: m.text }]
      }));
      historyForApi.push({ role: 'user', parts: [{ text: userMsg.text }] });

      const attemptCall = async (retries = 5, delay = 1000) => {
        try {
          const response = await fetch(url, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: historyForApi,
              systemInstruction: { parts: [{ text: systemPrompt }] }
            })
          });
          if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
          return await response.json();
        } catch (error) {
          if (retries > 0) {
            await new Promise(resolve => setTimeout(resolve, delay));
            return attemptCall(retries - 1, delay * 2);
          }
          throw error;
        }
      };

      const data = await attemptCall();
      const responseText = data.candidates?.[0]?.content?.parts?.[0]?.text || "Brak odpowiedzi.";

      const jsonMatch = responseText.match(/```json\n?([\s\S]*?)\n?```/);
      let cleanText = responseText;
      if (jsonMatch) {
        try {
          const actions = JSON.parse(jsonMatch[1].trim());
          actions.forEach(actionObj => {
            if (actionObj.action === 'ADD_TASK') {
              setTasks(prev => [...prev, { id: Date.now() + Math.random(), ...actionObj.payload }]);
            } else if (actionObj.action === 'UPDATE_TASK') {
              setTasks(prev => prev.map(t => t.id === actionObj.payload.id ? { ...t, ...actionObj.payload } : t));
            } else if (actionObj.action === 'UPDATE_TRACK') {
              setTracks(prev => prev.map(t => t.id === actionObj.payload.id ? { ...t, ...actionObj.payload } : t));
            }
          });
        } catch (e) {
          console.error("Parse JSON error", e);
        }
        cleanText = responseText.replace(/```json\n?[\s\S]*?\n?```/, '').trim();
      }

      setChatHistory(prev => [...prev, { role: 'model', text: cleanText }]);

    } catch (error) {
      setChatHistory(prev => [...prev, { role: 'model', text: "Błąd połączenia z serwerem." }]);
    } finally {
      setIsChatLoading(false);
    }
  };

  const renderAktualnosci = () => (
    <div className="space-y-6">
      <div className="flex bg-neutral-900 border border-neutral-800 p-2 rounded-lg gap-2 overflow-hidden mb-8">
        <button 
          onClick={() => setDashboardRole('Wex')}
          className={`flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-md font-bold uppercase tracking-widest transition-all ${dashboardRole === 'Wex' ? 'bg-purple-600/20 text-purple-400 border border-purple-500/50 shadow-inner' : 'text-neutral-500 hover:text-neutral-300 hover:bg-neutral-800'}`}
        >
          <User size={18} /> Wex (Twórca)
        </button>
        <button 
          onClick={() => setDashboardRole('Menedżer')}
          className={`flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-md font-bold uppercase tracking-widest transition-all ${dashboardRole === 'Menedżer' ? 'bg-fuchsia-600/20 text-fuchsia-400 border border-fuchsia-500/50 shadow-inner' : 'text-neutral-500 hover:text-neutral-300 hover:bg-neutral-800'}`}
        >
          <Briefcase size={18} /> Menedżer (Operacje)
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div className="bg-neutral-900 border border-neutral-800 p-4 rounded-lg">
          <p className="text-xs text-neutral-500 uppercase font-bold tracking-wider mb-1">🎯 Aktualny etap</p>
          <p className="text-lg font-bold text-purple-400">Miesiąc 1: Start Świata</p>
        </div>
        <div className="bg-neutral-900 border border-neutral-800 p-4 rounded-lg">
          <p className="text-xs text-neutral-500 uppercase font-bold tracking-wider mb-1">⏳ Najbliższy deadline</p>
          <p className="text-lg font-bold text-red-400">
            {dashboardRole === 'Wex' ? '05 Mar - Montaż "Ciemny Las"' : '08 Mar - Upload Dystrybucji'}
          </p>
        </div>
        <div className="bg-neutral-900 border border-neutral-800 p-4 rounded-lg col-span-1 lg:col-span-2 flex items-center justify-between">
          <div>
            <p className="text-xs text-neutral-500 uppercase font-bold tracking-wider mb-1">📊 ZASADA SEZONU</p>
            <p className="text-sm font-medium mt-1 text-neutral-300">
              1 klip w miesiącu. Finał = drop całości.
            </p>
          </div>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div className="space-y-6">
          <div className={`bg-neutral-900 border p-5 rounded-lg relative overflow-hidden ${dashboardRole === 'Wex' ? 'border-purple-600/50' : 'border-fuchsia-600/50'}`}>
            <div className={`absolute top-0 left-0 w-1 h-full ${dashboardRole === 'Wex' ? 'bg-purple-500' : 'bg-fuchsia-500'}`}></div>
            <div className="flex justify-between items-center mb-4">
              <h2 className={`text-xl font-black tracking-tight uppercase flex items-center gap-2 ${dashboardRole === 'Wex' ? 'text-purple-400' : 'text-fuchsia-400'}`}>
                <Zap className={dashboardRole === 'Wex' ? 'fill-purple-400' : 'fill-fuchsia-400'} /> CEL TYGODNIA: {dashboardRole}
              </h2>
            </div>
            <div className="mb-4 pb-4 border-b border-neutral-800">
              <p className="text-lg font-medium text-white">
                {dashboardRole === 'Wex' 
                  ? 'Zamknięcie montażu Ciemnego Lasu i przygotowanie materiałów dla Menedżera.'
                  : 'Zorganizowanie dystrybucji, content planu i pitchingu przed premierą.'}
              </p>
            </div>
            <div className="space-y-2">
              <p className="text-xs text-neutral-500 uppercase font-bold mb-2">Bieżące zadania ({dashboardRole}):</p>
              {tasks.filter(t => t.assignee === dashboardRole).slice(0, 5).map((task, i) => (
                <div key={task.id || i} className={`flex items-center gap-3 p-3 rounded border hover:border-neutral-500 transition-colors ${task.status === 'Gotowe' ? 'bg-neutral-950 border-neutral-800' : 'bg-neutral-900 border-neutral-700'}`}>
                  <button onClick={() => toggleTaskStatus(task.id)} className={`w-5 h-5 rounded flex items-center justify-center border transition-all ${task.status === 'Gotowe' ? 'bg-purple-500 border-purple-500' : 'border-neutral-600'}`}>
                    {task.status === 'Gotowe' && <CheckCircle size={14} className="text-neutral-950" />}
                  </button>
                  <span className={`${task.status === 'Gotowe' ? 'text-neutral-500 line-through' : 'text-neutral-200'}`}>
                    {task.title}
                  </span>
                </div>
              ))}
            </div>
          </div>
        </div>

        <div className="space-y-6">
          <div className="bg-neutral-900 border border-neutral-800 p-5 rounded-lg h-full flex flex-col">
            <h3 className={`font-bold uppercase tracking-wider mb-4 border-b border-neutral-800 pb-2 flex items-center justify-between ${dashboardRole === 'Wex' ? 'text-purple-400' : 'text-fuchsia-400'}`}>
              🚀 Priorytety Operacyjne
              <span className={`text-xs px-2 py-1 rounded ${dashboardRole === 'Wex' ? 'bg-purple-900/30 text-purple-400' : 'bg-fuchsia-900/30 text-fuchsia-400'}`}>
                Aktywne: {tasks.filter(t => t.assignee === dashboardRole && t.status !== 'Gotowe').length}
              </span>
            </h3>
            <div className="space-y-3 flex-grow overflow-y-auto">
              {tasks.filter(t => t.assignee === dashboardRole && t.status !== 'Gotowe').map(task => (
                <div key={task.id} className="text-sm bg-neutral-950 p-4 rounded border border-neutral-800 hover:border-neutral-600 transition-colors">
                  <div className="flex justify-between items-start mb-2">
                    <p className="font-medium text-neutral-200">{task.title}</p>
                  </div>
                  <div className="flex justify-between items-center text-xs mt-3">
                    <div className="flex gap-2">
                       <span className="bg-neutral-900 text-neutral-400 px-2 py-1 rounded font-bold uppercase">{task.category}</span>
                       <span className={`px-2 py-1 rounded border font-medium cursor-pointer ${getStatusColor(task.status)}`} onClick={() => toggleTaskStatus(task.id)}>{task.status}</span>
                    </div>
                    <span className="text-neutral-500 font-mono"><Clock size={12} className="inline mr-1"/>{task.deadline}</span>
                  </div>
                </div>
              ))}
              {tasks.filter(t => t.assignee === dashboardRole && t.status !== 'Gotowe').length === 0 && (
                <div className="text-center text-neutral-500 py-8 italic">Brak aktywnych zadań w tej chwili.</div>
              )}
            </div>
          </div>
        </div>
      </div>
    </div>
  );

  const renderTracklista = () => (
    <div className="bg-neutral-900 border border-neutral-800 rounded-lg overflow-hidden flex flex-col h-[calc(100vh-10rem)]">
      <div className="p-5 border-b border-neutral-800 flex justify-between items-center bg-neutral-950 shrink-0">
        <h2 className="text-xl font-black uppercase tracking-tight flex items-center gap-2 text-purple-400">
          <List className="text-purple-500" />
          1️⃣ Tracklista (Edytowalna)
        </h2>
        <div className="text-xs text-red-400 flex items-center gap-1 bg-red-950/30 px-3 py-1 rounded border border-red-900/50">
          <AlertTriangle size={14} /> Zmiany zapisują się automatycznie!
        </div>
      </div>
      <div className="overflow-auto flex-grow">
        <table className="w-full text-left text-sm whitespace-nowrap min-w-[1100px]">
          <thead className="bg-neutral-900 text-neutral-400 sticky top-0 z-10 shadow-md">
            <tr>
              <th className="p-3 w-12 text-center">Kolejność</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs">#</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs w-1/5">Tytuł Utworu</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs">Typ Wideo</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs">Moment Premiery</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs">Status Pracy</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs w-36">Wgraj Audio</th>
              <th className="p-3 font-semibold uppercase tracking-wider text-xs w-48">Odtwarzacz</th>
            </tr>
          </thead>
          <tbody className="divide-y divide-neutral-800/50">
            {tracks.map((track, idx) => (
              <tr key={track.id} className="hover:bg-neutral-800/30 transition-colors group">
                <td className="p-2 text-center">
                  <div className="flex flex-col items-center gap-1 opacity-0 group-hover:opacity-100 transition-opacity">
                    <button onClick={() => moveTrack(idx, 'up')} disabled={idx === 0} className="hover:text-purple-500 disabled:opacity-20 text-neutral-500"><ArrowUp size={16}/></button>
                    <button onClick={() => moveTrack(idx, 'down')} disabled={idx === tracks.length - 1} className="hover:text-purple-500 disabled:opacity-20 text-neutral-500"><ArrowDown size={16}/></button>
                  </div>
                </td>
                <td className="p-3 text-neutral-500 font-mono">{idx + 1}</td>
                <td className="p-3">
                  <input 
                    type="text" 
                    value={track.title || ''} 
                    onChange={(e) => handleTrackChange(track.id, 'title', e.target.value)}
                    className="w-full bg-transparent border border-transparent hover:border-neutral-700 focus:border-purple-500 focus:ring-1 focus:ring-purple-500 rounded px-2 py-1 text-white font-bold outline-none transition-all"
                  />
                  <div className="text-[10px] text-neutral-500 font-mono px-2 mt-1">{track.details || ''}</div>
                </td>
                <td className="p-3">
                  <input 
                    type="text" 
                    value={track.type || ''} 
                    onChange={(e) => handleTrackChange(track.id, 'type', e.target.value)}
                    className="w-full bg-transparent border border-transparent hover:border-neutral-700 focus:border-purple-500 focus:ring-1 focus:ring-purple-500 rounded px-2 py-1 text-neutral-400 outline-none transition-all"
                  />
                </td>
                <td className="p-3">
                  <input 
                    type="text" 
                    value={track.release || ''} 
                    onChange={(e) => handleTrackChange(track.id, 'release', e.target.value)}
                    className="w-full bg-transparent border border-transparent hover:border-neutral-700 focus:border-purple-500 focus:ring-1 focus:ring-purple-500 rounded px-2 py-1 text-neutral-300 outline-none transition-all"
                  />
                </td>
                <td className="p-3">
                  <select 
                    value={track.status || 'Koncept'} 
                    onChange={(e) => handleTrackChange(track.id, 'status', e.target.value)}
                    className={`bg-transparent outline-none cursor-pointer border border-transparent hover:border-neutral-700 focus:border-purple-500 rounded px-2 py-1 appearance-none ${getStatusColor(track.status)}`}
                  >
                    <option className="bg-neutral-900 text-white" value="Nagrane">Nagrane</option>
                    <option className="bg-neutral-900 text-white" value="Mix Gotowy">Mix Gotowy</option>
                    <option className="bg-neutral-900 text-white" value="Do mixu">Do mixu / masteru</option>
                    <option className="bg-neutral-900 text-white" value="W trakcie">W trakcie</option>
                    <option className="bg-neutral-900 text-white" value="Preprodukcja">Preprodukcja</option>
                    <option className="bg-neutral-900 text-white" value="Do zrobienia">Do zrobienia</option>
                    <option className="bg-neutral-900 text-white" value="Koncept">Koncept</option>
                  </select>
                </td>
                <td className="p-3">
                  <label className="flex items-center justify-center gap-2 cursor-pointer bg-neutral-800 hover:bg-neutral-700 text-neutral-300 px-3 py-1.5 rounded border border-neutral-700 transition-colors text-xs font-bold uppercase w-full">
                    <Upload size={14} /> {track.audioUrl ? 'Zmień' : 'Wgraj'}
                    <input type="file" accept="audio/*" className="hidden" onChange={(e) => handleAudioUpload(track.id, e)} />
                  </label>
                </td>
                <td className="p-3">
                  {track.audioUrl ? (
                    <div className="flex items-center gap-2">
                      <audio controls className="h-8 w-full outline-none" src={track.audioUrl} />
                    </div>
                  ) : (
                    <div className="text-[10px] text-neutral-600 italic font-medium uppercase tracking-wider flex items-center gap-2 justify-center py-2 bg-neutral-950/50 rounded border border-dashed border-neutral-800">
                      <Clock size={12} /> Brak pliku
                    </div>
                  )}
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );

  const renderDokumenty = () => (
    <div className="space-y-6">
      <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 mb-6 border-b border-neutral-800 pb-4">
        <h2 className="text-xl font-black uppercase tracking-tight flex items-center gap-2 text-purple-400">
          <Folder className="text-purple-500" /> 2️⃣ Dokumenty i Grafiki
        </h2>
        
        <form onSubmit={handleAddDocument} className="flex gap-2 w-full md:w-auto">
          <input 
            type="text" 
            value={newDocUrl}
            onChange={(e) => setNewDocUrl(e.target.value)}
            placeholder="Wklej link do Google Docs..." 
            className="flex-grow md:w-80 bg-neutral-900 border border-neutral-700 rounded px-4 py-2 text-neutral-200 focus:outline-none focus:border-purple-500 transition-colors text-sm"
          />
          <button 
            type="submit" 
            disabled={!newDocUrl.trim()}
            className="bg-purple-600 hover:bg-purple-500 text-white px-4 py-2 rounded font-bold uppercase tracking-wider transition-colors disabled:opacity-50 flex items-center gap-2 text-sm"
          >
            <Plus size={16} /> Dodaj
          </button>
        </form>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {docs.map(doc => (
          <div key={doc.id} className="bg-neutral-900 border border-neutral-800 rounded-lg overflow-hidden flex flex-col group hover:border-purple-500/50 transition-colors h-80">
            <div className="p-3 bg-neutral-950 border-b border-neutral-800 flex justify-between items-center shrink-0">
              <span className="font-bold text-sm text-neutral-200 truncate pr-2 flex items-center gap-2">
                {doc.type === 'image' ? <Camera size={14} className="text-fuchsia-400" /> : <FileText size={14} className="text-blue-400" />}
                {doc.title}
              </span>
            </div>
            <div className="flex-grow relative bg-neutral-950">
              {doc.type === 'image' ? (
                <div className="absolute inset-0 bg-cover bg-center" style={{ backgroundImage: `url(${doc.url})` }}>
                  <div className="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent mix-blend-overlay"></div>
                </div>
              ) : (
                <iframe 
                  src={doc.url} 
                  className="absolute inset-0 w-full h-full border-none bg-white" 
                  title={doc.title}
                />
              )}
            </div>
          </div>
        ))}
      </div>
    </div>
  );

  const renderTasks = () => (
    <div className="h-full flex flex-col">
      <h2 className="text-xl font-black uppercase tracking-tight mb-6 flex items-center gap-2 text-purple-400">
        <CheckSquare className="text-purple-500" /> 3️⃣ Tablica Zadań
      </h2>
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6 flex-grow">
        <div className="bg-neutral-900 border border-neutral-800 rounded-lg p-5 flex flex-col">
          <h3 className="text-lg font-bold uppercase text-purple-400 border-b border-neutral-800 pb-3 mb-4 flex items-center justify-between">
            🔥 Dla Mnie (Wex)
          </h3>
          <div className="space-y-3 flex-grow overflow-y-auto pr-2">
            {tasks.filter(t => t.assignee === 'Wex').map(task => (
              <div key={task.id} className="bg-neutral-950 border border-neutral-800 p-4 rounded-lg flex flex-col gap-3 hover:border-neutral-600 transition-colors">
                <div className="flex justify-between items-start gap-2">
                  <h4 className="font-medium text-neutral-100 leading-snug">{task.title}</h4>
                  <button onClick={() => toggleTaskStatus(task.id)} className={`shrink-0 px-2 py-1 rounded text-xs border font-medium cursor-pointer transition-all hover:brightness-125 ${getStatusColor(task.status)}`}>
                    {task.status}
                  </button>
                </div>
                <div className="flex justify-between items-end mt-auto">
                  <div className="flex gap-2 items-center">
                    <span className="text-[10px] uppercase font-bold text-neutral-500 bg-neutral-900 px-2 py-1 rounded">{task.category}</span>
                    <button onClick={() => handleBreakdownTask(task)} disabled={generatingTask[task.id]} className="text-[10px] uppercase font-bold text-fuchsia-400 bg-fuchsia-500/10 border border-fuchsia-500/20 px-2 py-1 rounded hover:bg-fuchsia-500/20 transition-colors flex items-center gap-1 disabled:opacity-50">
                      {generatingTask[task.id] ? <Loader2 size={12} className="animate-spin" /> : <Sparkles size={12} />} AI
                    </button>
                  </div>
                  <div className="flex items-center gap-3 text-xs text-neutral-400 font-mono">
                    <span className="flex items-center gap-1"><Clock size={12}/> {task.deadline}</span>
                    <span title={`Priorytet: ${task.priority}`}>{getPriorityIcon(task.priority)}</span>
                  </div>
                </div>
                {aiTaskSuggestions[task.id] && (
                  <div className="mt-2 p-3 bg-fuchsia-950/30 border border-fuchsia-500/30 rounded text-xs text-fuchsia-200 whitespace-pre-wrap font-sans">
                    {aiTaskSuggestions[task.id]}
                  </div>
                )}
              </div>
            ))}
          </div>
        </div>

        <div className="bg-neutral-900 border border-neutral-800 rounded-lg p-5 flex flex-col">
          <h3 className="text-lg font-bold uppercase text-fuchsia-400 border-b border-neutral-800 pb-3 mb-4 flex items-center justify-between">
            ⚙️ Dla Menedżera
          </h3>
          <div className="space-y-3 flex-grow overflow-y-auto pr-2">
            {tasks.filter(t => t.assignee === 'Menedżer').map(task => (
              <div key={task.id} className="bg-neutral-950 border border-neutral-800 p-4 rounded-lg flex flex-col gap-3 hover:border-neutral-600 transition-colors">
                <div className="flex justify-between items-start gap-2">
                  <h4 className="font-medium text-neutral-100 leading-snug">{task.title}</h4>
                  <button onClick={() => toggleTaskStatus(task.id)} className={`shrink-0 px-2 py-1 rounded text-xs border font-medium cursor-pointer transition-all hover:brightness-125 ${getStatusColor(task.status)}`}>
                    {task.status}
                  </button>
                </div>
                <div className="flex justify-between items-end mt-auto">
                  <div className="flex gap-2 items-center">
                    <span className="text-[10px] uppercase font-bold text-neutral-500 bg-neutral-900 px-2 py-1 rounded">{task.category}</span>
                    <button onClick={() => handleBreakdownTask(task)} disabled={generatingTask[task.id]} className="text-[10px] uppercase font-bold text-fuchsia-400 bg-fuchsia-500/10 border border-fuchsia-500/20 px-2 py-1 rounded hover:bg-fuchsia-500/20 transition-colors flex items-center gap-1 disabled:opacity-50">
                      {generatingTask[task.id] ? <Loader2 size={12} className="animate-spin" /> : <Sparkles size={12} />} AI
                    </button>
                  </div>
                  <div className="flex items-center gap-3 text-xs text-neutral-400 font-mono">
                    <span className="flex items-center gap-1"><Clock size={12}/> {task.deadline}</span>
                    <span title={`Priorytet: ${task.priority}`}>{getPriorityIcon(task.priority)}</span>
                  </div>
                </div>
                {aiTaskSuggestions[task.id] && (
                  <div className="mt-2 p-3 bg-fuchsia-950/30 border border-fuchsia-500/30 rounded text-xs text-fuchsia-200 whitespace-pre-wrap font-sans">
                    {aiTaskSuggestions[task.id]}
                  </div>
                )}
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );

  const renderCalendar = () => (
    <div className="space-y-8 max-w-5xl">
      <h2 className="text-xl font-black uppercase tracking-tight mb-6 flex items-center gap-2 text-purple-400">
        <CalendarIcon className="text-purple-500" /> 4️⃣ Kalendarz Wydarzeń
      </h2>
      
      <div>
        <h3 className="text-sm font-bold text-neutral-400 uppercase tracking-widest mb-4">Bieżący Tydzień</h3>
        <div className="grid grid-cols-2 md:grid-cols-7 gap-3">
          {weekDays.map((dayObj, i) => (
            <div key={i} className={`p-4 rounded-lg border flex flex-col items-center justify-center text-center ${dayObj.isToday ? 'bg-purple-500/10 border-purple-500 text-purple-400 shadow-[0_0_15px_rgba(168,85,247,0.15)]' : 'bg-neutral-900 border-neutral-800 text-neutral-400'}`}>
              <span className="text-xs uppercase font-bold mb-1">{dayObj.name}</span>
              <span className={`text-2xl font-black ${dayObj.isToday ? 'text-purple-400' : 'text-neutral-200'}`}>
                {dayObj.day}.{dayObj.month.toString().padStart(2, '0')}
              </span>
              {dayObj.isToday && <span className="text-[10px] mt-2 font-bold bg-purple-500 text-black px-2 py-0.5 rounded uppercase">Dziś</span>}
            </div>
          ))}
        </div>
      </div>

      <div>
        <h3 className="text-sm font-bold text-neutral-400 uppercase tracking-widest mb-4 flex items-center justify-between">
          Integracja Google Calendar
        </h3>
        <div className="bg-neutral-900 border border-neutral-800 rounded-lg overflow-hidden p-2 h-[500px]">
          <iframe 
            src="https://calendar.google.com/calendar/embed?height=600&wkst=2&bgcolor=%23171717&ctz=Europe%2FWarsaw&showTitle=0&showNav=1&showDate=1&showPrint=0&showTabs=1&showCalendars=0&showTz=0&mode=WEEK&src=YjQwYmQzMDUzYWYzMjdiZjJhN2ZhM2RkMzJjY2RiNDk5MDI2MzQ1ZWE5NGU3ZjE1NjRjMzNlYzBlYmQyMDQ4NUBncm91cC5jYWxlbmRhci5nb29nbGUuY29t&color=%23A855F7" 
            style={{ border: "solid 1px #262626", borderRadius: "8px" }} 
            width="100%" 
            height="100%" 
            frameBorder="0" 
            scrolling="no"
            title="Google Calendar"
          ></iframe>
        </div>
      </div>
    </div>
  );

  const renderSeason = () => (
    <div>
      <h2 className="text-xl font-black uppercase tracking-tight mb-6 flex items-center gap-2 text-purple-400">
        <Film className="text-purple-500" /> 5️⃣ Roadmapa: Sezon 1
      </h2>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {seasonRoadmap.map((monthData, idx) => (
          <div key={idx} className={`bg-neutral-900 border ${idx === 0 ? 'border-purple-500/50 shadow-[0_0_15px_rgba(168,85,247,0.1)]' : 'border-neutral-800'} rounded-lg p-6 flex flex-col`}>
            <p className={`text-xs font-bold uppercase tracking-widest mb-2 ${idx === 0 ? 'text-purple-400' : 'text-neutral-500'}`}>
              {monthData.month}
            </p>
            <h3 className="text-2xl font-black text-white mb-4 tracking-tight uppercase border-b border-neutral-800 pb-4">
              {monthData.title}
            </h3>
            <div className="flex-grow mb-6">
              <p className="text-sm text-neutral-400 leading-relaxed">
                {monthData.desc}
              </p>
            </div>
            <div className="mt-auto border-t border-neutral-800 pt-4">
              <button onClick={() => handleGeneratePromo(monthData, idx)} disabled={generatingPromo[idx]} className="w-full flex items-center justify-center gap-2 text-xs font-bold uppercase tracking-wider bg-neutral-800 hover:bg-neutral-700 text-neutral-300 py-2 px-4 rounded transition-colors disabled:opacity-50 border border-neutral-700 hover:border-neutral-500">
                {generatingPromo[idx] ? <Loader2 size={14} className="animate-spin" /> : <Sparkles size={14} />} Burza Mózgów Promo
              </button>
              {aiPromoPlans[idx] && (
                <div className="mt-4 p-3 bg-fuchsia-950/30 border border-fuchsia-500/30 rounded text-xs text-fuchsia-200 whitespace-pre-wrap font-sans leading-relaxed">
                  {aiPromoPlans[idx]}
                </div>
              )}
            </div>
          </div>
        ))}
      </div>
    </div>
  );

  const renderAnalytics = () => (
    <div className="max-w-4xl">
      <h2 className="text-xl font-black uppercase tracking-tight mb-6 flex items-center gap-2 text-purple-400">
        <LineChart className="text-purple-500" /> 6️⃣ Analityka (Post-Release)
      </h2>
      <div className="bg-neutral-900 border border-neutral-800 rounded-lg p-10 text-center flex flex-col items-center justify-center min-h-[400px]">
        <LineChart size={64} className="text-neutral-800 mb-6" />
        <h3 className="text-2xl font-bold text-neutral-500 uppercase tracking-tight mb-2">Brak Danych z Premier</h3>
        <p className="text-neutral-600 max-w-md">
          Moduł zostanie odblokowany po premierze klipu "Ciemny Las". Zbieramy tu liczby ze Spotify, retencję z YouTube i notatki do optymalizacji.
        </p>
      </div>
    </div>
  );

  return (
    <div className="min-h-screen bg-neutral-950 text-neutral-200 font-sans flex flex-col md:flex-row selection:bg-purple-500 selection:text-neutral-950">
      
      {/* SIDEBAR */}
      <nav className="md:w-64 bg-neutral-950 border-b md:border-b-0 md:border-r border-neutral-800 flex-shrink-0 flex flex-col">
        <div className="p-6 border-b border-neutral-800">
          <h1 className="text-xl font-black text-white tracking-tighter uppercase leading-none">
            Odwołali <br/><span className="text-purple-500">Loty</span>
          </h1>
          <p className="text-[10px] mt-2 font-mono text-neutral-600 uppercase tracking-widest">Projekt: Smoke Wanderer</p>
        </div>
        <div className="p-4 flex md:flex-col gap-2 overflow-x-auto md:overflow-visible pb-24 md:pb-4">
          {[
            { id: 'aktualnosci', icon: Home, label: '0. Aktualności' },
            { id: 'projekt', icon: Music, label: '1. Tracklista' },
            { id: 'dokumenty', icon: Folder, label: '2. Dokumenty' },
            { id: 'zadania', icon: CheckSquare, label: '3. Zadania' },
            { id: 'kalendarz', icon: CalendarIcon, label: '4. Kalendarz' },
            { id: 'sezon', icon: Film, label: '5. Mapa Sezonu' },
            { id: 'analityka', icon: LineChart, label: '6. Analityka' },
          ].map(item => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-all whitespace-nowrap
                ${activeTab === item.id 
                  ? 'bg-neutral-900 text-white border border-neutral-700 shadow-sm' 
                  : 'text-neutral-500 hover:text-neutral-300 hover:bg-neutral-900/50 border border-transparent'
                }`}
            >
              <item.icon size={18} className={activeTab === item.id ? 'text-purple-500' : ''} />
              {item.label}
            </button>
          ))}
        </div>
      </nav>

      {/* GŁÓWNA ZAWARTOŚĆ */}
      <main className="flex-grow p-4 md:p-8 overflow-y-auto">
        <div className="max-w-7xl mx-auto pb-20">
          {activeTab === 'aktualnosci' && renderAktualnosci()}
          {activeTab === 'projekt' && renderTracklista()}
          {activeTab === 'dokumenty' && renderDokumenty()}
          {activeTab === 'zadania' && renderTasks()}
          {activeTab === 'kalendarz' && renderCalendar()}
          {activeTab === 'sezon' && renderSeason()}
          {activeTab === 'analityka' && renderAnalytics()}
        </div>
      </main>

      {/* --- FLOATING AI ASSISTANT --- */}
      <div className="fixed bottom-6 right-6 z-50 flex flex-col items-end">
        {/* Okno Czatu */}
        {isChatOpen && (
          <div className="mb-4 w-96 max-w-[90vw] h-[500px] max-h-[70vh] bg-neutral-900 border border-purple-500/50 shadow-[0_0_30px_rgba(168,85,247,0.2)] rounded-xl flex flex-col overflow-hidden animate-in slide-in-from-bottom-5 fade-in duration-200">
            <div className="p-4 border-b border-neutral-800 bg-neutral-950 flex justify-between items-center shrink-0">
              <h2 className="font-bold text-sm tracking-widest uppercase flex items-center gap-2 text-white">
                <MessageSquare size={16} className="text-purple-500" /> AI Asystent
              </h2>
              <button onClick={() => setIsChatOpen(false)} className="text-neutral-500 hover:text-white transition-colors">
                <X size={20} />
              </button>
            </div>
            
            <div className="flex-grow overflow-y-auto p-4 space-y-4">
              {chatHistory.map((msg, idx) => (
                <div key={idx} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  <div className={`max-w-[85%] rounded-lg p-3 font-sans text-xs leading-relaxed ${msg.role === 'user' ? 'bg-purple-600 text-white font-medium rounded-br-none' : 'bg-neutral-800 text-neutral-200 border border-neutral-700 whitespace-pre-wrap rounded-bl-none'}`}>
                    {msg.text}
                  </div>
                </div>
              ))}
              {isChatLoading && (
                <div className="flex justify-start">
                  <div className="bg-neutral-800 text-neutral-400 border border-neutral-700 rounded-lg rounded-bl-none p-3 flex items-center gap-2 text-xs">
                    <Loader2 size={14} className="animate-spin" /> Przetwarzam komendę...
                  </div>
                </div>
              )}
              <div ref={chatEndRef} />
            </div>
            
            <div className="p-3 bg-neutral-950 border-t border-neutral-800 shrink-0">
              <form onSubmit={handleSendMessage} className="flex gap-2">
                <input 
                  type="text" 
                  value={chatInput}
                  onChange={(e) => setChatInput(e.target.value)}
                  placeholder="Polecenie (np. Zmień status...)" 
                  className="flex-grow bg-neutral-900 border border-neutral-700 rounded-lg px-3 py-2 text-neutral-200 text-sm focus:outline-none focus:border-purple-500 transition-colors"
                  disabled={isChatLoading}
                />
                <button 
                  type="submit" 
                  disabled={isChatLoading || !chatInput.trim()}
                  className="bg-purple-600 hover:bg-purple-500 text-white px-3 rounded-lg font-bold transition-colors disabled:opacity-50 flex items-center justify-center"
                >
                  <Send size={16} />
                </button>
              </form>
            </div>
          </div>
        )}

        {/* Przycisk Floating */}
        <button 
          onClick={() => setIsChatOpen(!isChatOpen)}
          className={`flex items-center gap-2 px-5 py-3 rounded-full font-bold uppercase tracking-wider shadow-lg transition-all ${isChatOpen ? 'bg-neutral-800 text-neutral-400 hover:bg-neutral-700' : 'bg-purple-600 text-white hover:bg-purple-500 hover:scale-105 shadow-[0_0_20px_rgba(168,85,247,0.4)]'}`}
        >
          {isChatOpen ? <X size={20} /> : <Sparkles size={20} />}
          {isChatOpen ? 'Zamknij' : 'AI Asystent'}
        </button>
      </div>

    </div>
  );
}
