# inditex.html
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Infoworks Pro AI - Dashboard Profesional</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- React & ReactDOM -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  <!-- Babel para compilar JSX en el navegador -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    /* Estilos minimalistas personalizados */
    .scrollbar-hide::-webkit-scrollbar {
      display: none;
    }
    .scrollbar-hide {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }
    /* Animación de pulsación suave para botones */
    .btn-active:active {
      transform: scale(0.96);
    }
    /* Animación de puntos de escritura de la IA */
    @keyframes typing {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-4px); }
    }
    .dot {
      animation: typing 1.2s infinite ease-in-out;
    }
    .dot:nth-child(2) { animation-delay: 0.2s; }
    .dot:nth-child(3) { animation-delay: 0.4s; }
  </style>
</head>
<body class="bg-slate-100 flex items-center justify-center min-h-screen p-4">

  <!-- Contenedor adaptativo en formato Dashboard de escritorio/tableta -->
  <div id="root" class="w-full max-w-4xl h-[700px] rounded-[32px] shadow-2xl overflow-hidden flex transition-all duration-300 bg-[#F8FAFC]"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useRef } = React;

    // --- ICONOS SVG NATIVOS PARA ESTABILIDAD ABSOLUTA ---
    const Icons = {
      Home: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>,
      Search: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>,
      User: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>,
      Settings: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>,
      Bell: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/></svg>,
      MessageSquare: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>,
      PlusCircle: () => <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>,
      Sliders: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><line x1="4" y1="21" x2="4" y2="14"/><line x1="4" y1="10" x2="4" y2="3"/><line x1="12" y1="21" x2="12" y2="12"/><line x1="12" y1="8" x2="12" y2="3"/><line x1="20" y1="21" x2="20" y2="16"/><line x1="20" y1="12" x2="20" y2="3"/><line x1="1" y1="14" x2="7" y2="14"/><line x1="9" y1="8" x2="15" y2="8"/><line x1="17" y1="16" x2="23" y2="16"/></svg>,
      Bookmark: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="m19 21-7-4-7 4V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16z"/></svg>,
      Heart: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/></svg>,
      MapPin: () => <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg>,
      Clock: () => <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>,
      CheckCircle: () => <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>,
      X: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>,
      ChevronLeft: () => <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><polyline points="15 18 9 12 15 6"/></svg>,
      ChevronRight: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><polyline points="9 18 15 12 9 6"/></svg>,
      Sparkles: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/><path d="m5 3 1 2.5L8.5 6 6 7 5 9.5 4 7 1.5 6 4 5Z"/><path d="m19 17 1 2.5 2.5.5-2.5 1-1 2.5-1-2.5-2.5-1 2.5-1Z"/></svg>,
      Trash: () => <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/><line x1="10" y1="11" x2="10" y2="17"/><line x1="14" y1="11" x2="14" y2="17"/></svg>,
      Send: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><line x1="22" y1="2" x2="11" y2="13"/><polyline points="22 2 15 22 11 13 2 9 22 2"/></svg>,
      Briefcase: () => <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M16 20V4a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/><rect width="20" height="14" x="2" y="6" rx="2"/></svg>,
      Lock: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>,
      Mail: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>,
      Eye: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0z"/><circle cx="12" cy="12" r="3"/></svg>,
      Award: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="8" r="7"/><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"/></svg>,
      Download: () => <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>,
      Shield: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>,
      RefreshCw: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="23 4 23 10 17 10"/><polyline points="1 20 1 14 7 14"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></svg>,
      Check: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
    };

    // --- COMPONENTES AUXILIARES GLOBALIZADOS PARA EVITAR PERDIDA DE ENFOQUE ---

    const SidebarNavItem = ({ icon, label, id, active, onClick, badge }) => (
      <button 
        onClick={() => onClick(id)}
        className={`flex flex-col items-center gap-1 py-3 rounded-[18px] transition-all btn-active w-full ${active ? 'text-blue-600 bg-blue-500/10 font-bold' : 'text-slate-400 hover:text-slate-600 opacity-85'}`}
      >
        <div className="relative">
          {icon}
          {badge > 0 && (
            <span className="absolute -top-1 -right-2 bg-red-500 text-white text-[8px] w-4.5 h-4.5 rounded-full flex items-center justify-center border-2 border-white font-bold animate-pulse">
              {badge}
            </span>
          )}
        </div>
        <span className="text-[8px] font-black uppercase tracking-tight mt-1">{label}</span>
      </button>
    );

    // Ventana de Chat con Respuestas de la IA con Voluntad Propia
    const ChatWindow = ({ chat, onBack, isDarkMode, theme, msgInput, setMsgInput, onSendMsg, isTyping }) => {
      const chatEndRef = useRef(null);

      useEffect(() => {
        chatEndRef.current?.scrollIntoView({ behavior: 'smooth' });
      }, [chat.messages, isTyping]);

      return (
        <div className={`absolute inset-0 z-[75] flex flex-col animate-in slide-in-from-right duration-300 ${theme.bg}`}>
          {/* Header del Chat */}
          <div className={`p-6 border-b flex items-center gap-4 ${theme.card}`}>
            <button onClick={onBack} className={`btn-active p-1.5 rounded-lg ${theme.textMain}`}>
              <Icons.ChevronLeft />
            </button>
            <img src={chat.avatar} className="w-10 h-10 rounded-full object-cover shadow-sm border border-slate-200 bg-white" />
            <div className="flex-1">
              <h4 className={`text-sm font-black flex items-center gap-1.5 ${theme.textMain}`}>
                {chat.name}
                {chat.isAiCoach && <span className="text-purple-500"><Icons.Sparkles /></span>}
              </h4>
              <div className="flex items-center gap-1.5 mt-0.5">
                <span className="text-[9px] bg-indigo-500/10 text-indigo-500 px-2 py-0.5 rounded-md font-bold uppercase tracking-wider">
                  IA: {chat.mood || 'Autónoma'}
                </span>
                <span className="text-[10px] text-green-500 font-bold uppercase">{chat.online ? 'En línea' : 'Desconectado'}</span>
              </div>
            </div>
          </div>
          
          {/* Cuerpo del Chat */}
          <div className="flex-1 overflow-y-auto p-6 space-y-4 scrollbar-hide pb-32">
            {chat.messages.map((m, i) => (
              <div key={i} className={`flex ${m.sender === 'me' ? 'justify-end' : 'justify-start'}`}>
                <div className={`max-w-[80%] px-4 py-3 rounded-2xl text-xs font-semibold ${m.sender === 'me' ? 'bg-blue-600 text-white rounded-tr-none shadow-md' : `${isDarkMode ? 'bg-slate-800 text-white border border-slate-700' : 'bg-slate-100 text-slate-800'} rounded-tl-none`}`}>
                  {m.text}
                </div>
              </div>
            ))}
            
            {/* Animación "IA Escribiendo..." */}
            {isTyping && (
              <div className="flex justify-start items-center gap-2 animate-pulse">
                <img src={chat.avatar} className="w-6 h-6 rounded-full object-cover bg-white" />
                <div className={`px-4 py-3 rounded-2xl flex items-center gap-1.5 ${isDarkMode ? 'bg-slate-800 border border-slate-700' : 'bg-slate-100'} rounded-tl-none`}>
                  <span className="w-1.5 h-1.5 bg-slate-400 rounded-full dot"></span>
                  <span className="w-1.5 h-1.5 bg-slate-400 rounded-full dot"></span>
                  <span className="w-1.5 h-1.5 bg-slate-400 rounded-full dot"></span>
                </div>
              </div>
            )}
            <div ref={chatEndRef} />
          </div>

          {/* Input del Chat Elevado para que sea siempre accesible */}
          <div className={`p-6 border-t pb-24 ${theme.card}`}>
            <div className={`flex items-center gap-2 rounded-2xl px-4 py-1 border ${theme.input}`}>
              <input 
                value={msgInput} 
                onChange={(e) => setMsgInput(e.target.value)} 
                onKeyPress={(e) => e.key === 'Enter' && onSendMsg()} 
                placeholder={isTyping ? "La IA está redactando su respuesta..." : "Pon a prueba la voluntad de la IA aquí..."}
                disabled={isTyping}
                className="flex-1 bg-transparent py-3 text-xs outline-none font-bold text-slate-700 focus:text-slate-900 disabled:opacity-50" 
              />
              <button onClick={onSendMsg} disabled={isTyping} className="text-blue-500 btn-active p-2 disabled:opacity-50">
                <Icons.Send />
              </button>
            </div>
          </div>
        </div>
      );
    };

    // Componente Principal de la Aplicación
    const App = () => {
      // --- ESTADOS DE LA APP ---
      const [isDarkMode, setIsDarkMode] = useState(false);
      const [activeTab, setActiveTab] = useState('home'); 
      const [searchQuery, setSearchQuery] = useState('');
      const [activeCategory, setActiveCategory] = useState('all'); 
      const [showFiltersModal, setShowFiltersModal] = useState(false);
      const [showNotifications, setShowNotifications] = useState(false);
      const [viewingStory, setViewingStory] = useState(null);
      const [viewingPostDetail, setViewingPostDetail] = useState(null);
      const [activeChat, setActiveChat] = useState(null);
      const [msgInput, setMsgInput] = useState(''); 
      const [isTyping, setIsTyping] = useState(false); 
      
      // Estado de la verificación biométrica simulada
      const [verifyingIdentity, setVerifyingIdentity] = useState(false);
      const [identityVerified, setIdentityVerified] = useState(false);

      // Código de verificación de 2FA simulado
      const [show2FAModal, setShow2FAModal] = useState(false);
      const [verificationCode, setVerificationCode] = useState('');

      // Ajustes específicos simulados interactivos
      const [settingsOptions, setSettingsOptions] = useState({
        emailAlerts: true,
        twoFactorAuth: false,
        profileVisibility: true,
        aiRecruiterMatching: true
      });
      
      const [exportingProfile, setExportingProfile] = useState(false);

      // Filtros de búsqueda personalizados
      const [filters, setFilters] = useState({
        modality: 'Todas',
        experience: 'Todos',
        salary: 'Todos'
      });

      // Estados de IA integrados para generación de vacantes
      const [isAiGenerating, setIsAiGenerating] = useState(false);
      const [aiStep, setAiStep] = useState('');
      const [aiGeneratedResults, setAiGeneratedResults] = useState([]);

      // Estados de Interacción Social y Candidaturas
      const [likedPosts, setLikedPosts] = useState(new Set([1, 102, 105]));
      const [savedPosts, setSavedPosts] = useState(new Set([2, 106]));
      
      // Registros dinámicos de fases de contratación por puesto aplicado
      const [appliedJobs, setAppliedJobs] = useState(new Set());
      const [jobStages, setJobStages] = useState({});

      // --- ESTADO DEL PERFIL COMPLETO ---
      const [userProfile, setUserProfile] = useState({
        name: 'Alejandro Martínez',
        role: 'Desarrollador Full Stack & UX Designer',
        dni: '12345678X',
        age: 28,
        gender: 'Masculino',
        location: 'Barcelona, España',
        education: 'Grado en Ingeniería de Software',
        experience: '4 años en startups fintech y agencias de desarrollo interactivo.',
        languages: [
          { id: 1, name: 'Español', level: 'Nativo' },
          { id: 2, name: 'Inglés', level: 'C1 Avanzado' },
          { id: 3, name: 'Francés', level: 'B1 Intermedio' }
        ],
        bio: 'Especialista en interfaces de usuario limpias y minimalistas usando React y Tailwind CSS.',
        avatar: 'https://images.unsplash.com/photo-1539571696357-5a69c17a67c6?w=400',
        skills: ['React', 'TypeScript', 'Tailwind', 'Figma', 'Node.js'],
        visibility: true,
        aiMatching: true
      });
      
      const [isEditingProfile, setIsEditingProfile] = useState(false);
      const [profileForm, setProfileForm] = useState({ ...userProfile });
      const [newLangName, setNewLangName] = useState('');
      const [newLangLevel, setNewLangLevel] = useState('B1');
      const [newSkillName, setNewSkillName] = useState('');

      // --- CHATS CON IA INTEGRADA CON VOLUNTAD PROPIA ---
      const [chats, setChats] = useState([
        { 
          id: 99, 
          name: 'Asistente IA de Entrevistas', 
          avatar: 'https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?w=100', 
          lastMsg: '¡Hola! Soy tu preparador de IA. ¿En qué empresa tienes una entrevista hoy?', 
          time: 'Ahora', 
          online: true, 
          isAiCoach: true,
          aiStage: 'select_company',
          mood: 'Desafiante',
          messages: [{ sender: 'them', text: '¡Hola Alejandro! Soy tu Asistente IA con voluntad propia. En lugar de preguntas típicas de manual, voy a retar tus respuestas con escenarios de crisis reales. ¿Para qué empresa nos preparamos hoy? Escribe "Tesla" o "Google".' }] 
        },
        { 
          id: 1, 
          name: 'Tesla HR Spain', 
          avatar: 'https://images.unsplash.com/photo-1617788138017-80ad40651399?w=100', 
          lastMsg: 'Hola Alejandro, ¿tienes disponibilidad para una entrevista el jueves?', 
          time: '14:20', 
          online: true, 
          isCompany: true,
          companyKey: 'tesla',
          mood: 'Impaciente',
          messages: [{ sender: 'them', text: 'Hola Alejandro, hemos visto tu perfil en Infoworks. Buscamos resolutividad inmediata y cero excusas en nuestra planta de baterías. ¿Tienes disponibilidad para una prueba técnica en vivo este jueves?' }] 
        },
        { 
          id: 2, 
          name: 'Google Talent', 
          avatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=100', 
          lastMsg: 'Hemos recibido y revisado tu candidatura con gran interés.', 
          time: 'Ayer', 
          online: false, 
          isCompany: true,
          companyKey: 'google',
          mood: 'Meticuloso',
          messages: [{ sender: 'them', text: 'Saludos, Alejandro. Hemos procesado tu postulación para el rol Cloud. En Google diseñamos sistemas para miles de millones de personas. ¿Estás preparado para un reto de escala masiva?' }] 
        },
        { 
          id: 3, 
          name: 'Limpiezas Premium S.L.', 
          avatar: 'https://images.unsplash.com/photo-1581578731548-c64695cc6952?w=100', 
          lastMsg: 'Gracias por enviar la información solicitada. El proceso sigue abierto.', 
          time: 'Lunes', 
          online: true, 
          isCompany: true,
          companyKey: 'limpieza',
          mood: 'Formal',
          messages: [{ sender: 'them', text: 'Buenas tardes Alejandro. Gestionamos la limpieza y desinfección de las sedes de mayor prestigio del sector financiero privado. Requerimos máxima discreción y profesionalidad.' }] 
        }
      ]);

      // --- NOTIFICACIONES INTERACTIVAS ---
      const [notifications, setNotifications] = useState([
        { id: 1, type: 'like', user: 'Laura Sanz', content: 'le ha gustado tu publicación sobre React.', time: '2m', read: false },
        { id: 2, type: 'apply', user: 'Tesla España', content: 'ha recibido tu postulación formal.', time: '1h', read: false },
        { id: 3, type: 'view', user: 'Amazon ES', content: 'ha visitado tu perfil profesional hoy.', time: '3h', read: true },
        { id: 4, type: 'message', user: 'Limpiezas Premium', content: 'ha actualizado el estado de tu proceso.', time: '1d', read: true }
      ]);

      const unreadCount = notifications.filter(n => !n.read).length;

      // --- BASE DE DATOS INICIAL AMPLIA Y DIVERSA ---
      const initialPosts = [
        {
          id: 1, type: 'job', author: 'Tesla España', role: 'Automoción',
          avatar: 'https://images.unsplash.com/photo-1617788138017-80ad40651399?w=100',
          content: 'Buscamos Ingenieros de Sistemas con experiencia en visión artificial y optimización de baterías en Valencia.',
          location: 'Valencia', modality: 'Presencial', experience: 'Senior', salary: '50k - 65k',
          requirements: 'Grado en Ingeniería, 3+ años en Python/C++, DNI/NIE comunitario.', likes: 342, time: 'Hace 10 min'
        },
        {
          id: 101, type: 'job', author: 'Limpiezas Premium S.L.', role: 'Servicios de Mantenimiento',
          avatar: 'https://images.unsplash.com/photo-1581578731548-c64695cc6952?w=100',
          content: 'Urgente: Buscamos 3 Operarios de Limpieza especializados en mantenimiento de oficinas de alto standing corporativo.',
          location: 'Madrid', modality: 'Presencial', experience: 'Junior', salary: '15k - 20k',
          requirements: 'Atención al detalle, puntualidad, permiso de trabajo en regla, DNI vigente.', likes: 45, time: 'Hace 1 h'
        },
        {
          id: 105, type: 'job', author: 'Hospital Privado Sevilla', role: 'Sanidad',
          avatar: 'https://images.unsplash.com/photo-1519494026892-80bbd2d6fd0d?w=100',
          content: 'Buscamos Enfermero/a de Urgencias. Turno rotativo. Contrato indefinido inmediato en sector privado.',
          location: 'Sevilla', modality: 'Presencial', experience: 'Junior', salary: '25k - 30k',
          requirements: 'Grado en Enfermería, DNI en regla, colegiación activa, alto sentido del compromiso.', likes: 112, time: 'Hace 2 h'
        },
        {
          id: 106, type: 'job', author: 'Colegio Montserrat', role: 'Educación',
          avatar: 'https://images.unsplash.com/photo-1546410531-b4c6c06ebec3?w=100',
          content: 'Solicitamos Profesor de Primaria Bilingüe Inglés para docencia de asignaturas de ciencias.',
          location: 'Barcelona', modality: 'Presencial', experience: 'Senior', salary: '25k - 30k',
          requirements: 'Magisterio, habilitación bilingüe, nivel de inglés certificado C1.', likes: 98, time: 'Hace 4 h'
        },
        {
          id: 2, type: 'talent', author: 'Sofía Chen', role: 'Diseñadora UX Senior',
          avatar: 'https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=100',
          content: 'Ofrezco mis servicios de diseño de interfaces minimalistas para empresas privadas en modelo remoto o híbrido.',
          location: 'Remoto', modality: 'Remoto', experience: 'Senior', salary: '35k - 45k',
          requirements: 'Figma experto, sistemas de diseño interactivo, inglés fluido.', likes: 189, time: 'Hace 3 h'
        },
        {
          id: 107, type: 'job', author: 'Restaurante El Faro', role: 'Hostelería',
          avatar: 'https://images.unsplash.com/photo-1554118811-1e0d58224f24?w=100',
          content: 'Se busca Jefe de Cocina para restaurante mediterráneo de prestigio. Elaboración de cartas creativas.',
          location: 'Málaga', modality: 'Presencial', experience: 'Senior', salary: '35k - 40k',
          requirements: 'Experiencia mínima de 5 años en puesto similar, DNI, dotes de liderazgo.', likes: 130, time: 'Hace 5 h'
        },
        {
          id: 102, type: 'job', author: 'Google Spain', role: 'Tecnología',
          avatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=100',
          content: 'Buscamos Cloud Solutions Architects para liderar la transformación de infraestructura crítica corporativa.',
          location: 'Madrid', modality: 'Híbrido', experience: 'Senior', salary: '60k+',
          requirements: 'Certificaciones Cloud, Kubernetes, inglés fluido C1.', likes: 921, time: 'Hace 1 d'
        },
        {
          id: 108, type: 'job', author: 'Residencial Las Lomas', role: 'Servicios',
          avatar: 'https://images.unsplash.com/photo-1584820927498-cafe4c1064db?w=100',
          content: 'Buscamos Jardinero/a Paisajista para mantenimiento de amplias zonas verdes privadas y piscinas.',
          location: 'Madrid', modality: 'Presencial', experience: 'Junior', salary: '15k - 20k',
          requirements: 'Experiencia con podas de altura, sistemas de riego, coche propio.', likes: 23, time: 'Hace 1 d'
        }
      ];

      // --- HISTORIAS ---
      const stories = [
        { id: 1, name: "Tú", avatar: userProfile.avatar, img: "https://images.unsplash.com/photo-1497215728101-856f4ea42174?w=600", content: "¡Día de oficina y código en Infoworks! ☕", isUser: true },
        { id: 2, name: "Marta Gómez", avatar: "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=100", img: "https://images.unsplash.com/photo-1531403009284-440f080d1e12?w=600", content: "¡Súper feliz de empezar como Lead UI en TechNova! 🎉" },
        { id: 3, name: "Tesla", avatar: 'https://images.unsplash.com/photo-1617788138017-80ad40651399?w=100', img: "https://images.unsplash.com/photo-1560179707-f14e90ef3623?w=600", content: "Nuevas vacantes de ingeniería en Valencia 🔋" },
        { id: 4, name: "David Ruiz", avatar: "https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100", img: "https://images.unsplash.com/photo-1621905251189-08b45d6a269e?w=600", content: "Mantenimiento completado en la nueva torre residencial ⚡" },
        { id: 5, name: "Google", avatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=100', img: "https://images.unsplash.com/photo-1542744173-8e7e53415bb0?w=600", content: "Workshop de IA en nuestras oficinas" },
        { id: 6, name: "Lucía F.", avatar: "https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=100", img: "https://images.unsplash.com/photo-1517256064527-09c53b2d0ec6?w=600", content: "Probando nuevos granos de café de especialidad ☕✨" }
      ];

      // --- SIMULADOR DE GENERACIÓN DE IA EN TIEMPO REAL ---
      const triggerAiGeneration = (query) => {
        if (!query.trim()) return;
        setIsAiGenerating(true);
        setAiGeneratedResults([]);

        const steps = [
          "Buscando concordancias algorítmicas...",
          "Sintetizando requisitos corporativos...",
          "Estructurando vacantes a tiempo real..."
        ];

        let currentStep = 0;
        setAiStep(steps[0]);

        const interval = setInterval(() => {
          currentStep++;
          if (currentStep < steps.length) {
            setAiStep(steps[currentStep]);
          } else {
            clearInterval(interval);
            
            const q = query.toLowerCase();
            let generated = [];

            if (q.includes('limp') || q.includes('mantenimiento') || q.includes('servicio')) {
              generated = [
                {
                  id: Date.now(), type: 'job', author: 'Servicios CleanPro S.A.', role: 'Servicios Privados',
                  avatar: 'https://images.unsplash.com/photo-1581578731548-c64695cc6952?w=100',
                  content: `[Generado por IA para "${query}"] Solicitamos Supervisor de Mantenimiento y Limpieza Integral para oficinas corporativas del sector privado.`,
                  location: 'Barcelona', modality: 'Presencial', experience: 'Mid-level', salary: '20k - 25k',
                  requirements: 'DNI verificado, disponibilidad horaria completa, curso de prevención.', likes: 14, time: 'Justo ahora • IA'
                }
              ];
            } else {
              generated = [
                {
                  id: Date.now(), type: 'job', author: `${query.charAt(0).toUpperCase() + query.slice(1)} Global Corp`, role: 'Especialista',
                  avatar: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=100',
                  content: `[Generado por IA para "${query}"] Vacante estratégica privada para profesional altamente cualificado en el sector de ${query}.`,
                  location: 'Remoto', modality: 'Remoto', experience: 'Senior', salary: '45k-55k',
                  requirements: `Estudios superiores en ${query}, DNI verificado, capacidad de incorporarse al instante.`, likes: 8, time: 'Justo ahora • IA'
                }
              ];
            }

            setAiGeneratedResults(generated);
            setIsAiGenerating(false);
          }
        }, 800);
      };

      // --- FILTRADO COMBINADO ---
      const allPosts = useMemo(() => [...aiGeneratedResults, ...initialPosts], [aiGeneratedResults]);

      const filteredPosts = useMemo(() => {
        return allPosts.filter(post => {
          const matchesSearch = !searchQuery || 
            post.content.toLowerCase().includes(searchQuery.toLowerCase()) ||
            post.author.toLowerCase().includes(searchQuery.toLowerCase()) ||
            post.role.toLowerCase().includes(searchQuery.toLowerCase());

          const matchesCategory = activeCategory === 'all' || post.type === activeCategory;
          const matchesModality = filters.modality === 'Todas' || post.modality === filters.modality;
          const matchesExperience = filters.experience === 'Todos' || post.experience === filters.experience;

          let matchesSalary = true;
          if (filters.salary !== 'Todos') {
            if (filters.salary === '<20k') matchesSalary = post.salary.includes('15k') || post.salary.includes('20k');
            if (filters.salary === '20k-40k') matchesSalary = post.salary.includes('20k') || post.salary.includes('35k') || post.salary.includes('25k') || post.salary.includes('30k');
            if (filters.salary === '>40k') matchesSalary = post.salary.includes('45k') || post.salary.includes('50k') || post.salary.includes('60k');
          }

          return matchesSearch && matchesCategory && matchesModality && matchesExperience && matchesSalary;
        });
      }, [allPosts, searchQuery, activeCategory, filters]);

      // --- MANEJADORES DE INTERACCIÓN ---
      const toggleLike = (id) => {
        const next = new Set(likedPosts);
        next.has(id) ? next.delete(id) : next.add(id);
        setLikedPosts(next);
      };

      const toggleSave = (id) => {
        const next = new Set(savedPosts);
        next.has(id) ? next.delete(id) : next.add(id);
        setSavedPosts(next);
      };

      // Inscribirse e inicializar fases del proceso activas
      const handleApply = (id) => {
        const next = new Set(appliedJobs);
        const target = allPosts.find(p => p.id === id);
        
        if (next.has(id)) {
          next.delete(id);
          // Eliminar el estado de fases
          const updatedStages = { ...jobStages };
          delete updatedStages[id];
          setJobStages(updatedStages);
        } else {
          next.add(id);
          // Inicializar fases interactivas simuladas en el paso 1
          setJobStages({
            ...jobStages,
            [id]: { step: 1, label: 'CV Recibido & Filtro de IA' }
          });

          // Disparar simulación de progreso automatizado tras 12s para demostración
          setTimeout(() => {
            setJobStages(prev => {
              if (prev[id] && prev[id].step === 1) {
                return { ...prev, [id]: { step: 2, label: 'Pre-evaluación superada' } };
              }
              return prev;
            });
          }, 12000);

          if (target) {
            setNotifications([
              { id: Date.now(), type: 'apply', user: target.author, content: 'ha confirmado la recepción de tu CV en Infoworks.', time: 'Ahora mismo', read: false },
              ...notifications
            ]);
          }
        }
        setAppliedJobs(next);
      };

      // Modificar paso del proceso aplicado de forma interactiva
      const promoteJobStep = (jobId) => {
        const current = jobStages[jobId] || { step: 1 };
        let nextStep = current.step + 1;
        let nextLabel = '';
        if (nextStep === 2) nextLabel = 'Filtro IA Superado';
        if (nextStep === 3) nextLabel = 'Entrevista Técnica Programada';
        if (nextStep === 4) nextLabel = 'Oferta de Contrato Recibida 🎉';
        if (nextStep > 4) {
          nextStep = 1;
          nextLabel = 'CV Recibido & Filtro de IA';
        }
        setJobStages({
          ...jobStages,
          [jobId]: { step: nextStep, label: nextLabel }
        });
      };

      const handleAddLanguage = () => {
        if (!newLangName.trim()) return;
        setProfileForm({
          ...profileForm,
          languages: [...profileForm.languages, { id: Date.now(), name: newLangName, level: newLangLevel }]
        });
        setNewLangName('');
      };

      const handleRemoveLanguage = (id) => {
        setProfileForm({
          ...profileForm,
          languages: profileForm.languages.filter(l => l.id !== id)
        });
      };

      // Gestor interactivo de habilidades
      const handleAddSkill = () => {
        if (!newSkillName.trim()) return;
        if (!profileForm.skills.includes(newSkillName)) {
          setProfileForm({
            ...profileForm,
            skills: [...profileForm.skills, newSkillName]
          });
        }
        setNewSkillName('');
      };

      const handleRemoveSkill = (skill) => {
        setProfileForm({
          ...profileForm,
          skills: profileForm.skills.filter(s => s !== skill)
        });
      };

      const saveProfile = () => {
        setUserProfile(profileForm);
        setIsEditingProfile(false);
      };

      // Simular verificación de identidad DNI con cámara IA
      const triggerDniVerification = () => {
        setVerifyingIdentity(true);
        setTimeout(() => {
          setVerifyingIdentity(false);
          setIdentityVerified(true);
          setNotifications([
            { id: Date.now(), type: 'system', user: 'Infoworks Trust', content: 'Tu identidad ha sido verificada correctamente mediante IA biométrica.', time: 'Ahora mismo', read: false },
            ...notifications
          ]);
        }, 3000);
      };

      // Exportación simulada del perfil del usuario
      const triggerExportData = () => {
        setExportingProfile(true);
        setTimeout(() => {
          setExportingProfile(false);
          alert("¡Tu currículum interactivo se ha compilado y descargado de manera segura en formato digital!");
        }, 1800);
      };

      // Abrir Chat directo desde el Feed
      const handleOpenChat = (author) => {
        const firstWord = author.toLowerCase().split(' ')[0];
        const existingChat = chats.find(c => c.name.toLowerCase().includes(firstWord));
        if (existingChat) {
          setActiveChat(existingChat);
          setActiveTab('explore');
        } else {
          const newChat = {
            id: Date.now(),
            name: author,
            avatar: 'https://images.unsplash.com/photo-1560179707-f14e90ef3623?w=100',
            lastMsg: '¡Hola! Gracias por contactar.',
            time: 'Ahora',
            online: true,
            isCompany: true,
            companyKey: firstWord,
            mood: 'Proactivo',
            messages: [{ sender: 'them', text: `¡Hola Alejandro! Gracias por tu interés en ${author}. ¿Tienes alguna pregunta sobre nuestra oferta de trabajo? Puedes preguntarme sobre el salario, requisitos de idiomas o la jornada de trabajo.` }]
          };
          setChats([newChat, ...chats]);
          setActiveChat(newChat);
          setActiveTab('explore');
        }
      };

      // Manejador del Envió de Mensaje en el Chat desde el Ámbito de App
      const handleSendChatMessage = () => {
        if (!msgInput.trim() || !activeChat || isTyping) return;

        const userMsg = { sender: 'me', text: msgInput };
        const updatedMessages = [...activeChat.messages, userMsg];

        // 1. Mostrar tu mensaje inmediatamente
        setChats(prevChats => prevChats.map(c => {
          if (c.id === activeChat.id) {
            const updated = { ...c, lastMsg: msgInput, messages: updatedMessages };
            setActiveChat(updated); 
            return updated;
          }
          return c;
        }));
        setMsgInput('');
        setIsTyping(true); // Activa la animación "IA Escribiendo..."

        // --- MOTOR DE RESPUESTAS IA CONTEXTUAL (Estilo LLM) ---
        setTimeout(() => {
          let botText = "";
          const userText = userMsg.text.toLowerCase();

          if (activeChat.isAiCoach) {
            // --- IA COACH DE ENTREVISTAS ---
            if (activeChat.aiStage === 'select_company') {
              if (userText.includes('tesla')) {
                botText = "¡Excelente elección! Tesla valora la innovación técnica. Primera pregunta: ¿Cómo optimizarías una aplicación React que recibe un volumen inmenso de telemetría de baterías en tiempo real para evitar renderizados innecesarios?";
                activeChat.aiStage = 'tesla_q1';
              } else if (userText.includes('google')) {
                botText = "¡Estupendo! Google se centra en algoritmos y sistemas escalables. Primera pregunta: ¿Cómo diseñarías una arquitectura de microservicios usando Kubernetes que soporte picos masivos de tráfico global de forma resiliente?";
                activeChat.aiStage = 'google_q1';
              } else {
                botText = "Entendido, simulemos una entrevista para un puesto general de Desarrollador Full Stack. Primera pregunta: Cuéntame sobre un problema técnico o logístico desafiante que hayas resuelto en tu trayectoria y cómo mediste el éxito de la solución.";
                activeChat.aiStage = 'general_q1';
              }
            } else if (activeChat.aiStage === 'tesla_q1') {
              botText = "¡Buen enfoque técnico! El uso de WebSockets o un middleware eficiente con virtualización de listas es crítico para que las interfaces de telemetría no colapsen el navegador. Segunda pregunta: ¿Cuál es tu experiencia trabajando bajo presión en metodologías ágiles como Kanban/Scrum, similar al ritmo que llevamos en la Gigafábrica?";
              activeChat.aiStage = 'tesla_q2';
            } else if (activeChat.aiStage === 'tesla_q2') {
              botText = "Fantástico, Alejandro. Tu biografía en Infoworks refleja precisamente esa capacidad de adaptación y resolución de problemas. He evaluado tus respuestas y tu nivel técnico es de Sobresaliente. ¡Estás totalmente listo para afrontar el proceso oficial! ¿Quieres entrenar con otra empresa? Escribe Google o Tesla.";
              activeChat.aiStage = 'select_company';
            } else if (activeChat.aiStage === 'google_q1') {
              botText = "Muy buena respuesta de arquitectura de red. El balanceo de carga global (GSLB) y los autoescalados horizontales basados en CPU/Memoria son obligatorios. Segunda pregunta: En Google priorizamos la simplicidad. ¿Cómo le explicarías a un cliente no técnico de forma simple qué es la latencia de red?";
              activeChat.aiStage = 'google_q2';
            } else {
              botText = "Excelente análisis. He evaluado tus respuestas cruzándolas con tu perfil de Ingeniero de Software de Infoworks. Tienes habilidades sólidas en React, TypeScript y comunicación. ¿Quieres practicar de nuevo? Escribe Tesla o Google.";
              activeChat.aiStage = 'select_company';
            }
          } else if (activeChat.isCompany) {
            // --- IA RECLUTADOR CORPORATIVO ---
            if (userText.includes('salario') || userText.includes('cuanto') || userText.includes('pag') || userText.includes('dinero') || userText.includes('bajo') || userText.includes('mas')) {
              if (activeChat.companyKey === 'tesla') {
                botText = `Para este rol de ingeniería en Valencia, el rango asignado es de 50k - 65k anuales más opciones de acciones de Tesla Inc. Sin embargo, analizando tu perfil verificado de Infoworks, veo que cuentas con sólidos estudios técnicos. Si realizas una prueba técnica excelente este jueves, la IA tiene margen para autorizar hasta 70k anuales de salida. ¿Te resultaría atractiva esta contrapropuesta Alejandro?`;
              } else if (activeChat.companyKey === 'google') {
                botText = `En Google Spain, los roles Cloud de rango Senior tienen una banda salarial a partir de 60k con compensación variable en acciones de Alphabet. Tu perfil de Ingeniero de Software de Barcelona encaja perfectamente. El presupuesto máximo del rol puede subir un 10% si demuestras dominio de arquitecturas Kubernetes distribuidas.`;
              } else {
                botText = `El salario para este puesto es altamente competitivo y se define en base a tu experiencia de 4 años demostrable y aptitudes en tu perfil.`;
              }
            } else if (userText.includes('requisito') || userText.includes('estudio') || userText.includes('idioma')) {
              botText = `Hemos analizado tu perfil, Alejandro. Vemos que cuentas con "${userProfile.education}" y tu nivel de inglés C1 se ajusta perfectamente a lo que requerimos para este rol internacional.`;
            } else if (userText.includes('dni') || userText.includes('documento')) {
              botText = `Correcto. Para la formalización del contrato privado con la empresa requerimos tu DNI o NIE en vigor, el cual vemos que ya tienes verificado en tu espacio de Infoworks.`;
            } else if (userText.includes('jornada') || userText.includes('horario') || userText.includes('remoto')) {
              botText = `Ofrecemos un modelo híbrido flexible con presencia requerida de 1 día a la semana en nuestras oficinas centrales y horarios flexibles con enfoque en objetivos.`;
            } else if (userText.includes('hola') || userText.includes('buenas')) {
              botText = `¡Hola Alejandro! Un placer saludarte. Estábamos justamente revisando tu postulación de UX/Fullstack. ¿Tienes alguna pregunta en particular sobre las condiciones o el equipo?`;
            } else {
              botText = `Entendido, Alejandro. He transmitido tus comentarios y disponibilidad directamente al responsable de contratación del área. ¿Te viene bien una llamada breve mañana para formalizar la propuesta?`;
            }
          } else {
            botText = `¡Hola Alejandro! Gracias por escribirnos a través del portal de Infoworks. He recibido tu mensaje correctamente y estaré encantado de resolver cualquier duda técnica o salarial que tengas sobre la vacante.`;
          }

          setChats(prevChats => prevChats.map(c => {
            if (c.id === activeChat.id) {
              const updatedWithBot = [...updatedMessages, { sender: 'them', text: botText }];
              const updatedChatObj = { ...c, lastMsg: botText, messages: updatedWithBot };
              setActiveChat(updatedChatObj); // Actualizar pantalla de chat abierta
              return updatedChatObj;
            }
            return c;
          }));
          setIsTyping(false); // Apagar animación de escritura
        }, 1200);
      };

      // --- ESTILOS VISUALES ---
      const theme = {
        bg: isDarkMode ? 'bg-[#0F172A]' : 'bg-[#F8FAFC]',
        card: isDarkMode ? 'bg-[#1E293B] border-[#2D3748]' : 'bg-white border-[#E2E8F0]',
        textMain: isDarkMode ? 'text-white' : 'text-[#0F172A]',
        textSub: isDarkMode ? 'text-slate-400' : 'text-slate-500',
        input: isDarkMode ? 'bg-[#1E293B] text-white border-[#2D3748]' : 'bg-white text-slate-900 border-[#E2E8F0]',
        nav: isDarkMode ? 'bg-[#1E293B] border-r border-[#2D3748]' : 'bg-white border-r border-[#E2E8F0]',
        border: isDarkMode ? 'border-slate-800' : 'border-slate-100'
      };

      return (
        <div className={`w-full h-full flex transition-colors duration-300 relative ${theme.bg}`}>
          
          {/* BARRA LATERAL IZQUIERDA DE NAVEGACIÓN */}
          <aside className={`w-[80px] flex flex-col items-center py-8 justify-between shrink-0 z-40 transition-all ${theme.nav}`}>
            <div className="flex flex-col items-center gap-8 w-full">
              {/* Logo iconizado */}
              <div className="w-11 h-11 rounded-2xl bg-blue-600 flex items-center justify-center text-white font-black text-xl italic shadow-md shadow-blue-500/20">
                I
              </div>
              
              {/* Botones de navegación lateral */}
              <div className="flex flex-col gap-4 w-full px-2">
                <SidebarNavItem icon={<Icons.Home />} label="Inicio" id="home" active={activeTab === 'home'} onClick={setActiveTab} />
                <SidebarNavItem icon={<Icons.MessageSquare />} label="Chats" id="explore" active={activeTab === 'explore'} onClick={setActiveTab} />
                <SidebarNavItem icon={<Icons.Briefcase />} label="Procesos" id="jobs" active={activeTab === 'jobs'} onClick={setActiveTab} badge={appliedJobs.size} />
                <SidebarNavItem icon={<Icons.User />} label="Perfil" id="profile" active={activeTab === 'profile'} onClick={setActiveTab} />
                <SidebarNavItem icon={<Icons.Settings />} label="Ajustes" id="settings" active={activeTab === 'settings'} onClick={setActiveTab} />
              </div>
            </div>

            {/* Parte inferior: Modo Oscuro */}
            <div className="flex flex-col items-center gap-6">
              <button 
                onClick={() => setIsDarkMode(!isDarkMode)} 
                className={`p-2 rounded-xl border transition-all btn-active text-[10px] font-black uppercase ${isDarkMode ? 'bg-slate-800 border-slate-700 text-yellow-400' : 'bg-slate-50 border-slate-200 text-slate-600'}`}
              >
                {isDarkMode ? 'SOL' : 'LUN'}
              </button>
              <img 
                src={userProfile.avatar} 
                onClick={() => { setActiveTab('profile'); setActiveChat(null); }} 
                className="w-10 h-10 rounded-full object-cover border-2 border-blue-500 shadow-md cursor-pointer hover:scale-105 transition-transform bg-white" 
                alt="user avatar" 
              />
            </div>
          </aside>

          {/* ÁREA DE CONTENIDO CENTRAL */}
          <div className="flex-1 flex flex-col min-w-0 h-full relative">
            
            {/* VISOR DE HISTORIAS */}
            {viewingStory && (
              <div className="absolute inset-0 z-[100] bg-black flex flex-col animate-in fade-in duration-300">
                <div className="flex-1 relative">
                  <img src={viewingStory.img} className="w-full h-full object-cover opacity-80" alt="story" />
                  <div className="absolute inset-0 bg-gradient-to-b from-black/60 via-transparent to-black/80" />
                  <div className="absolute top-12 left-6 right-6 flex justify-between items-center text-white">
                    <div className="flex items-center gap-3">
                      <img src={viewingStory.avatar} className="w-10 h-10 rounded-full border-2 border-white object-cover" />
                      <span className="font-bold text-sm">{viewingStory.name}</span>
                    </div>
                    <button onClick={() => setViewingStory(null)} className="p-2 bg-white/20 rounded-full btn-active">
                      <Icons.X />
                    </button>
                  </div>
                  <div className="absolute bottom-20 left-8 right-8 text-white text-center">
                    <p className="text-lg font-bold">"{viewingStory.content}"</p>
                  </div>
                </div>
              </div>
            )}

            {/* VENTANA CHAT ACTIVO (Conectada a la función externa con estado de escritura) */}
            {activeChat && (
              <ChatWindow 
                chat={activeChat} 
                onBack={() => setActiveChat(null)} 
                isDarkMode={isDarkMode} 
                theme={theme}
                msgInput={msgInput}
                setMsgInput={setMsgInput}
                onSendMsg={handleSendChatMessage}
                isTyping={isTyping}
              />
            )}

            {/* DETALLES DE VACANTE */}
            {viewingPostDetail && (
              <div className={`absolute inset-0 z-[60] flex flex-col animate-in slide-in-from-bottom duration-300 ${theme.bg}`}>
                <div className={`p-6 border-b flex justify-between items-center bg-white/50 backdrop-blur-md ${theme.card}`}>
                  <button onClick={() => setViewingPostDetail(null)} className={`p-2 rounded-xl border btn-active ${theme.card}`}>
                    <Icons.ChevronLeft />
                  </button>
                  <span className={`text-[10px] font-black uppercase tracking-widest ${theme.textSub}`}>Detalle de Anuncio</span>
                  <div className="w-10"></div>
                </div>
                <div className="flex-1 overflow-y-auto p-6 space-y-6 scrollbar-hide">
                  <div className="flex flex-col items-center text-center">
                    <img src={viewingPostDetail.avatar} className="w-20 h-20 rounded-[24px] object-cover border shadow-md mb-4" />
                    <h3 className={`text-xl font-black ${theme.textMain}`}>{viewingPostDetail.author}</h3>
                    <p className="text-blue-500 text-xs font-bold uppercase mt-1">{viewingPostDetail.role}</p>
                  </div>
                  <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                    <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Propuesta / Perfil</h4>
                    <p className={`text-sm leading-relaxed ${theme.textMain}`}>{viewingPostDetail.content}</p>
                  </div>
                  <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                    <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Requisitos</h4>
                    <p className={`text-xs leading-relaxed font-bold ${theme.textMain}`}>{viewingPostDetail.requirements}</p>
                  </div>
                </div>
                <div className="p-6 border-t pb-24">
                  <button 
                    onClick={() => { handleApply(viewingPostDetail.id); setViewingPostDetail(null); }}
                    className={`w-full py-4 rounded-2xl font-black text-xs uppercase tracking-widest transition-all btn-active ${appliedJobs.has(viewingPostDetail.id) ? 'bg-green-500 text-white shadow-lg shadow-green-500/20' : 'bg-blue-600 text-white shadow-lg shadow-blue-500/20'}`}
                  >
                    {appliedJobs.has(viewingPostDetail.id) ? 'Inscrito ✓' : 'Inscribirse'}
                  </button>
                </div>
              </div>
            )}

            {/* MODAL NOTIFICACIONES TOTALMENTE INTERACTIVO */}
            {showNotifications && (
              <div className={`absolute top-24 left-6 right-6 z-[60] rounded-[32px] shadow-2xl border p-5 animate-in slide-in-from-top-4 duration-300 ${theme.card}`}>
                <div className="flex justify-between items-center mb-4">
                  <div>
                    <h3 className={`text-sm font-black uppercase tracking-wider ${theme.textMain}`}>Notificaciones</h3>
                    <p className="text-[10px] font-bold text-blue-500">Tienes {unreadCount} sin leer</p>
                  </div>
                  <div className="flex gap-2">
                    <button 
                      onClick={() => setNotifications(notifications.map(n => ({...n, read: true})))} 
                      className="text-[9px] font-bold text-blue-500 hover:underline uppercase btn-active"
                    >
                      Marcar todo
                    </button>
                    <button 
                      onClick={() => setNotifications([])} 
                      className="text-[9px] font-bold text-red-500 hover:underline uppercase btn-active"
                    >
                      Limpiar
                    </button>
                  </div>
                </div>
                <div className="space-y-3 max-h-64 overflow-y-auto scrollbar-hide">
                  {notifications.length > 0 ? (
                    notifications.map(n => (
                      <div 
                        key={n.id} 
                        onClick={() => setNotifications(notifications.map(item => item.id === n.id ? {...item, read: true} : item))}
                        className={`flex items-center gap-3 p-3 rounded-xl transition-all relative ${n.read ? 'opacity-50' : 'bg-blue-500/5'}`}
                      >
                        <div className="flex-1">
                          <p className={`text-[11px] ${theme.textMain}`}><span className="font-bold">{n.user}</span> {n.content}</p>
                          <span className="text-[9px] text-slate-400 font-bold block mt-1">{n.time}</span>
                        </div>
                        <button 
                          onClick={(e) => { e.stopPropagation(); setNotifications(notifications.filter(item => item.id !== n.id)); }}
                          className="text-slate-400 hover:text-red-500 p-1 rounded-md btn-active"
                        >
                          <Icons.Trash />
                        </button>
                      </div>
                    ))
                  ) : (
                    <p className="text-xs text-center text-slate-400 py-6 font-bold">No tienes notificaciones pendientes.</p>
                  )}
                </div>
                <button onClick={() => setShowNotifications(false)} className="w-full mt-4 py-2 bg-blue-600 text-white rounded-xl font-black text-[9px] uppercase tracking-wider btn-active">Cerrar</button>
              </div>
            )}

            {/* MODAL DE FILTROS PERSONALIZADOS */}
            {showFiltersModal && (
              <div className="absolute inset-0 z-50 bg-black/60 backdrop-blur-xs flex flex-col justify-end animate-in fade-in duration-200">
                <div className={`rounded-t-[32px] p-6 border-t animate-in slide-in-from-bottom duration-300 ${theme.card}`}>
                  <div className="flex justify-between items-center mb-6">
                    <h3 className={`text-base font-black uppercase tracking-wider ${theme.textMain}`}>Filtros Avanzados</h3>
                    <button 
                      onClick={() => { setShowFiltersModal(false); }} 
                      className="p-2 bg-slate-500/10 rounded-full text-slate-400 hover:text-red-500 transition-colors btn-active"
                    >
                      <Icons.X />
                    </button>
                  </div>

                  <div className="space-y-5 mb-8">
                    {/* Modalidad */}
                    <div>
                      <p className={`text-[10px] font-black uppercase tracking-wider mb-2 ${theme.textSub}`}>Modalidad laboral</p>
                      <div className="flex gap-2">
                        {['Todas', 'Presencial', 'Híbrido', 'Remoto'].map(mod => (
                          <button 
                            key={mod}
                            onClick={() => setFilters({ ...filters, modality: mod })}
                            className={`flex-1 py-2 rounded-xl text-xs font-bold transition-all btn-active ${filters.modality === mod ? 'bg-blue-600 text-white shadow-md' : `${isDarkMode ? 'bg-slate-800 text-slate-400' : 'bg-slate-100 text-slate-500'}`}`}
                          >
                            {mod}
                          </button>
                        ))}
                      </div>
                    </div>

                    {/* Experiencia */}
                    <div>
                      <p className={`text-[10px] font-black uppercase tracking-wider mb-2 ${theme.textSub}`}>Nivel de Experiencia</p>
                      <div className="flex gap-2">
                        {['Todos', 'Junior', 'Senior'].map(lvl => (
                          <button 
                            key={lvl}
                            onClick={() => setFilters({ ...filters, experience: lvl })}
                            className={`flex-1 py-2 rounded-xl text-xs font-bold transition-all btn-active ${filters.experience === lvl ? 'bg-blue-600 text-white shadow-md' : `${isDarkMode ? 'bg-slate-800 text-slate-400' : 'bg-slate-100 text-slate-500'}`}`}
                          >
                            {lvl}
                          </button>
                        ))}
                      </div>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <button 
                      onClick={() => {
                        setFilters({ modality: 'Todas', experience: 'Todos', salary: 'Todos' });
                        setShowFiltersModal(false);
                      }}
                      className={`flex-1 py-3 rounded-xl text-xs font-bold border btn-active ${theme.textSub}`}
                    >
                      Restablecer
                    </button>
                    <button 
                      onClick={() => setShowFiltersModal(false)}
                      className="flex-1 py-3 bg-blue-600 text-white rounded-xl font-bold text-xs btn-active"
                    >
                      Aplicar Filtros
                    </button>
                  </div>
                </div>
              </div>
            )}

            {/* CONTENIDO INTERNO DESPLAZABLE */}
            <div className="flex-1 overflow-y-auto scrollbar-hide">
              
              {/* HEADER DE SECCIÓN */}
              <div className="px-6 pt-6 pb-2 flex justify-between items-center">
                <div>
                  <h2 className={`text-2xl font-black ${theme.textMain}`}>
                    {activeTab === 'home' && "Inicio"}
                    {activeTab === 'explore' && "Mensajes"}
                    {activeTab === 'jobs' && "Procesos"}
                    {activeTab === 'profile' && "Perfil"}
                    {activeTab === 'settings' && "Ajustes"}
                  </h2>
                  <p className="text-[10px] font-bold text-blue-500 uppercase tracking-widest">Infoworks Ecosystem</p>
                </div>
                <div className="flex gap-2">
                  <button 
                    onClick={() => setShowNotifications(!showNotifications)}
                    className={`p-2.5 rounded-xl border relative transition-all btn-active ${theme.card}`}
                  >
                    <Icons.Bell />
                    {unreadCount > 0 && <span className="absolute top-1 right-1 w-2.5 h-2.5 bg-red-500 rounded-full border-2 border-white animate-pulse" />}
                  </button>
                </div>
              </div>

              {/* 1. HOME TAB */}
              {activeTab === 'home' && (
                <div className="animate-in fade-in pb-8">
                  {/* Historias */}
                  <div className="flex gap-3.5 overflow-x-auto px-6 py-4 scrollbar-hide">
                    {stories.map(s => (
                      <div key={s.id} onClick={() => setViewingStory(s)} className="flex flex-col items-center gap-2 shrink-0 cursor-pointer group">
                        <div className={`w-[58px] h-[58px] rounded-[18px] p-0.5 border-2 ${s.isUser ? 'border-dashed border-slate-300' : 'border-blue-500'} bg-white group-active:scale-95 transition-all`}>
                          <img src={s.avatar} className="w-full h-full rounded-[14px] object-cover bg-white" />
                        </div>
                        <span className={`text-[9px] font-black uppercase tracking-wider ${theme.textSub}`}>{s.name}</span>
                      </div>
                    ))}
                  </div>

                  {/* Buscador de Alto Impacto con Margen de seguridad */}
                  <div className="px-6 mb-4">
                    <div className={`flex items-center gap-3 border-2 px-4 py-3 rounded-2xl ${theme.input}`}>
                      <Icons.Search />
                      <input 
                        placeholder="Escribe un sector (ej: limpieza, react, enfermero)..."
                        className="bg-transparent flex-1 text-xs font-bold outline-none border-none focus:ring-0 w-full"
                        value={searchQuery}
                        onChange={(e) => setSearchQuery(e.target.value)}
                      />
                      {searchQuery && (
                        <button 
                          onClick={() => { setSearchQuery(''); setAiGeneratedResults([]); }}
                          className="text-slate-400 hover:text-red-500 btn-active"
                        >
                          <Icons.X />
                        </button>
                      )}
                    </div>

                    {searchQuery.trim().length > 2 && (
                      <button 
                        onClick={() => triggerAiGeneration(searchQuery)}
                        className="w-full mt-3 bg-gradient-to-r from-blue-600 to-indigo-600 text-white py-3 px-4 rounded-xl flex items-center justify-center gap-2 text-xs font-black uppercase tracking-wider hover:shadow-lg transition-all btn-active"
                      >
                        <Icons.Sparkles />
                        Generar vacantes con IA
                      </button>
                    )}
                  </div>

                  {/* Filtros Rápidos */}
                  <div className="flex gap-2 px-6 mb-6 overflow-x-auto scrollbar-hide">
                    <button 
                      onClick={() => setShowFiltersModal(true)}
                      className={`flex items-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-bold border transition-all whitespace-nowrap btn-active ${theme.card} ${theme.textMain}`}
                    >
                      <Icons.Sliders /> Filtros {Object.values(filters).filter(v => v !== 'Todas' && v !== 'Todos').length > 0 && `(${Object.values(filters).filter(v => v !== 'Todas' && v !== 'Todos').length})`}
                    </button>
                    {['all', 'job', 'talent'].map(cat => (
                      <button 
                        key={cat}
                        onClick={() => setActiveCategory(cat)}
                        className={`px-5 py-2.5 rounded-xl text-xs font-bold capitalize transition-all whitespace-nowrap btn-active ${activeCategory === cat ? 'bg-blue-600 text-white shadow-lg' : `${theme.card} ${theme.textSub}`}`}
                      >
                        {cat === 'all' ? 'Todo' : cat === 'job' ? 'Empresas' : 'Candidatos'}
                      </button>
                    ))}
                  </div>

                  {/* Carga de IA */}
                  {isAiGenerating && (
                    <div className="mx-6 p-8 rounded-3xl bg-blue-500/5 border border-blue-500/20 text-center animate-pulse mb-6">
                      <p className="text-xs font-black text-blue-600 uppercase mb-1">IA Generando vacantes...</p>
                      <p className={`text-[11px] font-bold ${theme.textSub}`}>{aiStep}</p>
                    </div>
                  )}

                  {/* Feed de anuncios */}
                  <div className="space-y-4 pb-20">
                    {filteredPosts.map(post => (
                      <div key={post.id} className={`mx-6 rounded-[24px] p-5 border shadow-sm transition-all ${theme.card}`}>
                        <div className="flex justify-between items-start mb-4">
                          <div className="flex items-center gap-3 cursor-pointer" onClick={() => setViewingPostDetail(post)}>
                            <img src={post.avatar} className="w-11 h-11 rounded-[16px] object-cover bg-white" />
                            <div>
                              <h4 className={`text-sm font-black flex items-center gap-1 ${theme.textMain}`}>
                                {post.author}
                                {post.type !== 'talent' && <span className="text-blue-500"><Icons.CheckCircle /></span>}
                              </h4>
                              <p className="text-[10px] font-bold text-blue-500 uppercase tracking-tight mt-1">{post.role}</p>
                            </div>
                          </div>
                          <button onClick={() => toggleSave(post.id)} className={`btn-active ${savedPosts.has(post.id) ? 'text-blue-500' : 'text-slate-300'}`}>
                            <Icons.Bookmark />
                          </button>
                        </div>

                        <p className={`text-xs font-medium leading-relaxed mb-4 line-clamp-3 cursor-pointer ${theme.textMain}`} onClick={() => setViewingPostDetail(post)}>{post.content}</p>

                        <div className="flex items-center gap-4 text-slate-400 text-[10px] font-bold mb-4">
                          <span className="flex items-center gap-1"><Icons.MapPin /> {post.location}</span>
                          <span className="flex items-center gap-1"><Icons.Clock /> {post.time}</span>
                          {post.salary && <span className="text-green-500 bg-green-500/10 px-2 py-0.5 rounded font-black">{post.salary}</span>}
                        </div>

                        <div className={`flex justify-between items-center pt-3 border-t ${theme.border}`}>
                          <div className="flex gap-4">
                            <button onClick={() => toggleLike(post.id)} className={`flex items-center gap-1 text-xs font-bold btn-active ${likedPosts.has(post.id) ? 'text-red-500' : 'text-slate-400'}`}>
                              <Icons.Heart /> {post.likes}
                            </button>
                            <button onClick={() => handleOpenChat(post.author)} className="flex items-center gap-1 text-xs font-bold text-slate-400 btn-active">
                              <Icons.MessageSquare /> Chat
                            </button>
                          </div>

                          {post.type === 'job' ? (
                            <button 
                              onClick={() => handleApply(post.id)}
                              className={`px-4 py-2 rounded-xl text-[10px] font-black uppercase tracking-wider btn-active ${appliedJobs.has(post.id) ? 'bg-green-500 text-white shadow-md' : 'bg-blue-600 text-white shadow-md'}`}
                            >
                              {appliedJobs.has(post.id) ? 'Inscrito ✓' : 'Inscribirse'}
                            </button>
                          ) : (
                            <button onClick={() => handleOpenChat(post.author)} className="px-4 py-2 bg-slate-900 text-white rounded-xl text-[10px] font-black uppercase btn-active">Contactar</button>
                          )}
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {/* 2. CHATS LIST TAB */}
              {activeTab === 'explore' && (
                <div className="p-6 animate-in slide-in-from-right pb-24">
                  <div className="space-y-3">
                    {chats.map(chat => (
                      <div key={chat.id} onClick={() => setActiveChat(chat)} className={`p-4 rounded-[24px] border flex items-center gap-4 cursor-pointer hover:scale-[1.01] transition-all btn-active ${theme.card}`}>
                        <div className="relative">
                          <img src={chat.avatar} className="w-14 h-14 rounded-2xl object-cover bg-white" />
                          {chat.online && <span className="absolute -bottom-1 -right-1 w-4 h-4 bg-green-500 border-2 border-white rounded-full" />}
                        </div>
                        <div className="flex-1">
                          <div className="flex justify-between items-center mb-1">
                            <h4 className={`text-sm font-black flex items-center gap-1.5 ${theme.textMain}`}>
                              {chat.name}
                              {chat.isAiCoach && <span className="text-purple-500"><Icons.Sparkles /></span>}
                            </h4>
                            <span className="text-[9px] text-slate-400 font-bold">{chat.time}</span>
                          </div>
                          <p className="text-xs text-slate-400 line-clamp-1">{chat.lastMsg}</p>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {/* 3. SEGUIMIENTO DE PROCESOS INTERACTIVOS */}
              {activeTab === 'jobs' && (
                <div className="p-6 animate-in slide-in-from-right pb-24">
                  <div className="space-y-4">
                    {Array.from(appliedJobs).map(id => {
                      const p = allPosts.find(post => post.id === id);
                      if (!p) return null;
                      const stage = jobStages[id] || { step: 1, label: 'CV Recibido & Filtro de IA' };
                      
                      return (
                        <div key={`stage-${id}`} className={`p-5 rounded-[24px] border ${theme.card}`}>
                          <div className="flex items-center justify-between mb-4">
                            <div className="flex items-center gap-3">
                              <img src={p.avatar} className="w-10 h-10 rounded-xl" />
                              <div>
                                <h4 className={`text-xs font-black ${theme.textMain}`}>{p.author}</h4>
                                <p className="text-[9px] font-semibold text-blue-500">{p.role}</p>
                              </div>
                            </div>
                            <span className="text-[9px] font-black bg-blue-500/10 text-blue-600 px-2 py-1 rounded">
                              Fase {stage.step} de 4
                            </span>
                          </div>

                          {/* Línea de tiempo interactiva de progreso */}
                          <div className="relative pt-1 mb-4">
                            <div className="flex mb-2 items-center justify-between">
                              <div>
                                <span className="text-[10px] font-black inline-block py-1 px-2.5 uppercase rounded-full bg-blue-200 text-blue-800">
                                  {stage.label}
                                </span>
                              </div>
                              <div className="text-right">
                                <span className="text-xs font-semibold inline-block text-blue-600">
                                  {stage.step * 25}%
                                </span>
                              </div>
                            </div>
                            <div className="overflow-hidden h-2 mb-4 text-xs flex rounded bg-blue-200">
                              <div style={{ width: `${stage.step * 25}%` }} className="shadow-none flex flex-col text-center whitespace-nowrap text-white justify-center bg-blue-600 transition-all duration-500"></div>
                            </div>
                          </div>

                          <div className="flex justify-between gap-2">
                            <button 
                              onClick={() => promoteJobStep(id)}
                              className="flex-1 py-2 bg-slate-900 text-white hover:bg-slate-800 rounded-xl text-[10px] font-black uppercase tracking-wider btn-active"
                            >
                              Avanzar Fase de IA
                            </button>
                            <button 
                              onClick={() => handleApply(id)}
                              className="py-2 px-3 bg-red-100 hover:bg-red-200 text-red-600 rounded-xl text-[10px] btn-active"
                            >
                              Retirar
                            </button>
                          </div>
                        </div>
                      );
                    })}
                    {appliedJobs.size === 0 && (
                      <div className="py-20 text-center opacity-40">
                        <p className={`text-sm font-bold ${theme.textMain}`}>No te has inscrito a ningún proceso.</p>
                      </div>
                    )}
                  </div>
                </div>
              )}

              {/* 4. PERFIL EDITABLE CON VERIFICACIÓN BIOMÉTRICA */}
              {activeTab === 'profile' && (
                <div className="flex-1 animate-in fade-in pb-24">
                  {/* Cabecera del perfil */}
                  <div className="relative h-32 bg-blue-600 rounded-3xl mx-6 mt-4 shadow-lg overflow-hidden">
                    {/* Fondo decorativo minimalista */}
                    <div className="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]"></div>
                    <div className="absolute top-4 left-6 right-6 flex justify-between items-center text-white">
                      <span className="text-[10px] font-black uppercase tracking-wider flex items-center gap-1.5">
                        Ficha Profesional {identityVerified && <span className="text-emerald-400 font-bold">● Verificada</span>}
                      </span>
                      <button 
                        onClick={() => {
                          if (isEditingProfile) saveProfile();
                          else {
                            setProfileForm({ ...userProfile });
                            setIsEditingProfile(true);
                          }
                        }}
                        className="px-4 py-1.5 bg-white/20 hover:bg-white/30 rounded-xl backdrop-blur-md text-xs font-black uppercase btn-active"
                      >
                        {isEditingProfile ? 'Guardar' : 'Editar'}
                      </button>
                    </div>
                    <div className="absolute -bottom-8 left-6 flex items-end gap-3">
                      <div className="relative">
                        <img src={userProfile.avatar} className="w-16 h-16 rounded-[18px] border-4 border-[#F8FAFC] shadow-lg object-cover bg-white" />
                        {identityVerified && (
                          <span className="absolute -top-1.5 -right-1.5 bg-blue-500 rounded-full p-1 border-2 border-white shadow">
                            <Icons.Check />
                          </span>
                        )}
                      </div>
                      <div className="mb-1">
                        <h3 className="text-sm font-black text-slate-800 flex items-center gap-1">{userProfile.name}</h3>
                        <p className="text-[9px] font-bold text-slate-500 flex items-center gap-1"><Icons.MapPin /> {userProfile.location}</p>
                      </div>
                    </div>
                  </div>

                  <div className="pt-12 px-6 space-y-4">
                    {/* Botón Verificación de DNI interactivo */}
                    {!identityVerified && (
                      <div className={`p-4 rounded-2xl border ${theme.card} flex items-center justify-between bg-gradient-to-r from-blue-500/5 to-indigo-500/5`}>
                        <div>
                          <p className={`text-xs font-black ${theme.textMain}`}>Verifica tu identidad con IA</p>
                          <p className="text-[9px] text-slate-400 font-bold">Desbloquea ofertas privadas premium</p>
                        </div>
                        <button 
                          onClick={triggerDniVerification}
                          disabled={verifyingIdentity}
                          className="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-xl text-[10px] font-black uppercase tracking-wider btn-active disabled:opacity-50"
                        >
                          {verifyingIdentity ? "Escaneando..." : "Verificar DNI"}
                        </button>
                      </div>
                    )}

                    {isEditingProfile ? (
                      <div className={`p-5 rounded-[24px] border space-y-3 ${theme.card}`}>
                        <div>
                          <label className="text-[9px] font-black text-slate-400 uppercase">Nombre Completo</label>
                          <input className={`w-full p-2.5 rounded-xl border text-xs font-bold ${theme.input}`} value={profileForm.name} onChange={e => setProfileForm({ ...profileForm, name: e.target.value })} />
                        </div>
                        <div className="grid grid-cols-2 gap-2">
                          <div>
                            <label className="text-[9px] font-black text-slate-400 uppercase">DNI / NIE</label>
                            <input className={`w-full p-2.5 rounded-xl border text-xs font-bold ${theme.input}`} value={profileForm.dni} onChange={e => setProfileForm({ ...profileForm, dni: e.target.value })} />
                          </div>
                          <div>
                            <label className="text-[9px] font-black text-slate-400 uppercase">Edad (Años)</label>
                            <input type="number" className={`w-full p-2.5 rounded-xl border text-xs font-bold ${theme.input}`} value={profileForm.age} onChange={e => setProfileForm({ ...profileForm, age: parseInt(e.target.value) || 0 })} />
                          </div>
                        </div>
                        <div>
                          <label className="text-[9px] font-black text-slate-400 uppercase">Titulación / Estudios</label>
                          <input className={`w-full p-2.5 rounded-xl border text-xs font-bold ${theme.input}`} value={profileForm.education} onChange={e => setProfileForm({ ...profileForm, education: e.target.value })} />
                        </div>
                        <div>
                          <label className="text-[9px] font-black text-slate-400 uppercase">Experiencia Profesional</label>
                          <textarea rows="3" className={`w-full p-2.5 rounded-xl border text-xs font-bold ${theme.input}`} value={profileForm.experience} onChange={e => setProfileForm({ ...profileForm, experience: e.target.value })} />
                        </div>
                        
                        {/* Gestor interactivo de Idiomas */}
                        <div className="space-y-2">
                          <label className="text-[9px] font-black text-slate-400 uppercase">Nivel de Idiomas</label>
                          <div className="flex gap-2">
                            <input placeholder="Idioma..." className={`flex-1 p-2 rounded-xl border text-xs font-bold ${theme.input}`} value={newLangName} onChange={e => setNewLangName(e.target.value)} />
                            <select className={`p-2 rounded-xl border text-xs font-bold ${theme.input}`} value={newLangLevel} onChange={e => setNewLangLevel(e.target.value)}>
                              <option value="A1">A1</option>
                              <option value="A2">A2</option>
                              <option value="B1">B1</option>
                              <option value="B2">B2</option>
                              <option value="C1">C1</option>
                              <option value="C2">C2</option>
                            </select>
                            <button onClick={handleAddLanguage} className="p-2.5 bg-blue-600 text-white rounded-xl text-xs font-black btn-active">+</button>
                          </div>
                          <div className="space-y-1.5 mt-2">
                            {profileForm.languages.map(lang => (
                              <div key={lang.id} className="flex justify-between items-center bg-slate-500/5 p-2.5 rounded-lg text-xs">
                                <span className={`font-bold ${theme.textMain}`}>{lang.name} - {lang.level}</span>
                                <span onClick={() => handleRemoveLanguage(lang.id)} className="text-red-500 font-bold hover:underline btn-active cursor-pointer">Eliminar</span>
                              </div>
                            ))}
                          </div>
                        </div>

                        {/* Gestor de habilidades (Skills) */}
                        <div className="space-y-2 border-t pt-3">
                          <label className="text-[9px] font-black text-slate-400 uppercase">Aptitudes Profesionales</label>
                          <div className="flex gap-2">
                            <input 
                              placeholder="Ej: Node.js, Ventas..." 
                              className={`flex-1 p-2 rounded-xl border text-xs font-bold ${theme.input}`} 
                              value={newSkillName} 
                              onChange={e => setNewSkillName(e.target.value)} 
                              onKeyPress={e => e.key === 'Enter' && handleAddSkill()}
                            />
                            <button onClick={handleAddSkill} className="p-2.5 bg-blue-600 text-white rounded-xl text-xs font-black btn-active">+</button>
                          </div>
                          <div className="flex flex-wrap gap-1.5 mt-2">
                            {profileForm.skills.map(s => (
                              <span key={s} className="px-2 py-1 bg-slate-100 text-slate-700 rounded-lg text-[9px] font-black flex items-center gap-1">
                                {s}
                                <span onClick={() => handleRemoveSkill(s)} className="text-red-500 hover:text-red-700 cursor-pointer font-bold">×</span>
                              </span>
                            ))}
                          </div>
                        </div>
                      </div>
                    ) : (
                      <div className="space-y-4">
                        <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                          <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Identificación</h4>
                          <p className={`text-xs font-bold ${theme.textMain}`}>DNI: {userProfile.dni}</p>
                          <p className={`text-xs font-bold ${theme.textMain}`}>Edad/Género: {userProfile.age} años, {userProfile.gender}</p>
                        </div>
                        <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                          <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Estudios & Trayectoria</h4>
                          <p className={`text-xs font-black ${theme.textMain}`}>{userProfile.education}</p>
                          <p className={`text-xs font-medium leading-relaxed mt-2 ${theme.textSub}`}>{userProfile.experience}</p>
                        </div>
                        <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                          <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Idiomas</h4>
                          <div className="space-y-1">
                            {userProfile.languages.map(lang => (
                              <div key={lang.id} className="flex justify-between text-xs py-1 border-b border-slate-500/5 last:border-0">
                                <span className={`font-bold ${theme.textMain}`}>{lang.name}</span>
                                <span className="text-blue-500 font-bold">{lang.level}</span>
                              </div>
                            ))}
                          </div>
                        </div>
                        <div className={`p-5 rounded-[24px] border ${theme.card}`}>
                          <h4 className="text-[10px] font-black uppercase tracking-widest mb-3 text-slate-400">Aptitudes Verificadas</h4>
                          <div className="flex flex-wrap gap-1.5">
                            {userProfile.skills.map(s => (
                              <span key={s} className="px-2.5 py-1 bg-blue-500/10 text-blue-600 rounded-lg text-[9px] font-black uppercase tracking-wider">
                                {s}
                              </span>
                            ))}
                          </div>
                        </div>
                      </div>
                    )}
                  </div>
                </div>
              )}

              {/* 5. AJUSTES TAB */}
              {activeTab === 'settings' && (
                <div className="p-6 animate-in slide-in-from-right pb-24">
                  <div className="space-y-4">
                    {/* Panel de alertas e integraciones */}
                    <div className={`p-5 rounded-[32px] border ${theme.card}`}>
                      <h3 className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-4">Comunicaciones</h3>
                      <div className="space-y-4">
                        <div className="flex items-center justify-between">
                          <div>
                            <p className={`text-xs font-black ${theme.textMain}`}>Alertas por Email</p>
                            <p className="text-[10px] text-slate-400 font-bold">Recibir ofertas recomendadas</p>
                          </div>
                          <div 
                            onClick={() => setSettingsOptions({ ...settingsOptions, emailAlerts: !settingsOptions.emailAlerts })}
                            className={`w-12 h-6 rounded-full p-1 cursor-pointer transition-all ${settingsOptions.emailAlerts ? 'bg-blue-600' : 'bg-slate-300'}`}
                          >
                            <div className={`w-4 h-4 bg-white rounded-full transition-transform ${settingsOptions.emailAlerts ? 'translate-x-6' : 'translate-x-0'}`} />
                          </div>
                        </div>

                        <div className="flex items-center justify-between border-t pt-4">
                          <div>
                            <p className={`text-xs font-black ${theme.textMain}`}>Doble Factor (2FA)</p>
                            <p className="text-[10px] text-slate-400 font-bold">Máxima protección de acceso</p>
                          </div>
                          <div 
                            onClick={() => setSettingsOptions({ ...settingsOptions, twoFactorAuth: !settingsOptions.twoFactorAuth })}
                            className={`w-12 h-6 rounded-full p-1 cursor-pointer transition-all ${settingsOptions.twoFactorAuth ? 'bg-blue-600' : 'bg-slate-300'}`}
                          >
                            <div className={`w-4 h-4 bg-white rounded-full transition-transform ${settingsOptions.twoFactorAuth ? 'translate-x-6' : 'translate-x-0'}`} />
                          </div>
                        </div>
                      </div>
                    </div>

                    {/* Exportación y Descarga */}
                    <div className={`p-5 rounded-[32px] border ${theme.card}`}>
                      <h3 className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-4">Herramientas Profesionales</h3>
                      <button 
                        onClick={triggerExportData}
                        disabled={exportingProfile}
                        className="w-full flex items-center justify-between p-3 bg-blue-500/10 hover:bg-blue-500/20 text-blue-600 rounded-2xl transition-all"
                      >
                        <span className="text-xs font-black uppercase tracking-wider flex items-center gap-2">
                          <Icons.Download /> {exportingProfile ? 'Compilando CV...' : 'Exportar CV Interactivo'}
                        </span>
                        <Icons.ChevronRight />
                      </button>
                    </div>

                    {/* Privacidad de visualización */}
                    <div className={`p-5 rounded-[32px] border ${theme.card}`}>
                      <h3 className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-4">Privacidad</h3>
                      <div className="flex items-center justify-between">
                        <div>
                          <p className={`text-xs font-black ${theme.textMain}`}>Perfil Visitable</p>
                          <p className="text-[10px] text-slate-400 font-bold">Empresas privadas pueden contactarte</p>
                        </div>
                        <div 
                          onClick={() => setUserProfile({ ...userProfile, visibility: !userProfile.visibility })}
                          className={`w-12 h-6 rounded-full p-1 cursor-pointer transition-all ${userProfile.visibility ? 'bg-blue-600' : 'bg-slate-300'}`}
                        >
                          <div className={`w-4 h-4 bg-white rounded-full transition-transform ${userProfile.visibility ? 'translate-x-6' : 'translate-x-0'}`} />
                        </div>
                      </div>
                    </div>

                    {/* Peligro */}
                    <div className={`p-5 rounded-[32px] border border-red-500/10 ${isDarkMode ? 'bg-red-500/5' : 'bg-red-50'}`}>
                      <h3 className="text-[10px] font-black text-red-500 uppercase tracking-widest mb-3">Zona de Peligro</h3>
                      <button 
                        onClick={() => { if(confirm("¿Seguro que deseas eliminar tu cuenta de Infoworks? Esta acción es irreversible.")) alert("Cuenta eliminada correctamente."); }}
                        className="w-full py-3 bg-red-600 hover:bg-red-700 text-white rounded-xl font-bold text-xs uppercase"
                      >
                        Eliminar mi Cuenta
                      </button>
                    </div>
                  </div>
                </div>
              )}

            </div>
          </div>

        </div>
      );
    };

    // Renderizado Seguro de la App
    const rootEl = document.getElementById('root');
    const root = ReactDOM.createRoot(rootEl);
    root.render(<App />);
  </script>
</body>
</html>

```
