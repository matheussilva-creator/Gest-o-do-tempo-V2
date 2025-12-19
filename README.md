import React, { useState, useMemo } from 'react';
import { 
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, 
  PieChart, Pie, Cell, LineChart, Line 
} from 'recharts';
import { 
  LayoutDashboard, Calendar, CheckSquare, Settings, 
  TrendingUp, Clock, AlertCircle, Zap, FileText, 
  ChevronRight, BrainCircuit, PlusCircle, Download, Trash2 
} from 'lucide-react';

// --- CONFIGURAÇÃO DE CATEGORIAS ---
const CATEGORIES = [
  'Recorrentes',
  'Combinados',
  'Reunião',
  'Feiras / Eventos',
  'Off',
  'Treinamentos'
];

const COLORS = {
  'Recorrentes': '#64748b',    // Slate
  'Combinados': '#2563eb',     // Blue
  'Reunião': '#f59e0b',        // Amber
  'Feiras / Eventos': '#8b5cf6', // Violet
  'Off': '#ef4444',            // Red
  'Treinamentos': '#10b981'    // Emerald
};

// --- DADOS INICIAIS (MOCK) ---
const INITIAL_ACTIVITIES = [
  { id: 1, date: '2025-12-15', title: 'Ler e-mails e organizar mês', description: 'Triagem inicial e priorização', category: 'Recorrentes', time: '08:00' },
  { id: 2, date: '2025-12-15', title: 'Reunião de Pauta', description: 'Alinhamento mensal com agência', category: 'Reunião', time: '10:00' },
  { id: 3, date: '2025-12-16', title: 'Análise de SEO', description: 'Revisão de palavras-chave ingredientes', category: 'Combinados', time: '14:00' },
  { id: 4, date: '2025-12-17', title: 'FCE Pharma', description: 'Visita técnica e networking', category: 'Feiras / Eventos', time: '09:00' },
  { id: 5, date: '2025-12-18', title: 'Treinamento SalesForce', description: 'Módulo de automação avançada', category: 'Treinamentos', time: '16:00' },
  { id: 6, date: '2025-12-19', title: 'Fechamento Semanal', description: 'Relatórios para diretoria', category: 'Recorrentes', time: '17:00' }
];

const Card = ({ title, value, icon: Icon, subtext, color = "text-blue-600" }) => (
  <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 flex items-start justify-between">
    <div>
      <p className="text-sm font-medium text-slate-500 mb-1">{title}</p>
      <h3 className="text-2xl font-bold text-slate-800">{value}</h3>
      <p className="text-xs text-slate-400 mt-2">{subtext}</p>
    </div>
    <div className={`p-3 rounded-lg bg-opacity-10 ${color.replace('text', 'bg')}`}>
      <Icon className={`w-6 h-6 ${color}`} />
    </div>
  </div>
);

const SectionHeader = ({ title, subtitle }) => (
  <div className="mb-6">
    <h2 className="text-xl font-bold text-slate-800">{title}</h2>
    <p className="text-sm text-slate-500">{subtitle}</p>
  </div>
);

export default function DoremusApp() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [activities, setActivities] = useState(INITIAL_ACTIVITIES);
  
  // Estado do Formulário
  const [form, setForm] = useState({
    title: '',
    description: '',
    date: new Date().toISOString().split('T')[0],
    category: 'Recorrentes',
    time: '09:00'
  });

  // --- LÓGICA DE DADOS ---
  
  // Calcula distribuição para o gráfico
  const chartData = useMemo(() => {
    const counts = {};
    CATEGORIES.forEach(cat => counts[cat] = 0);
    
    activities.forEach(act => {
      if (counts[act.category] !== undefined) {
        counts[act.category]++;
      }
    });

    return Object.keys(counts).map(key => ({
      name: key,
      value: counts[key],
      color: COLORS[key] || '#ccc'
    })).filter(item => item.value > 0);
  }, [activities]);

  // Calcula total de horas (estimado 1h por atividade para demo)
  const totalActivities = activities.length;

  // --- HANDLERS ---

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!form.title || !form.description) return;

    const newActivity = {
      id: Date.now(),
      ...form
    };

    setActivities(prev => [newActivity, ...prev]);
    
    // Reset form parcial
    setForm(prev => ({
      ...prev,
      title: '',
      description: ''
    }));
    
    // Feedback visual simples
    alert('Atividade registrada com sucesso! O painel foi atualizado.');
  };

  const handleDelete = (id) => {
    setActivities(prev => prev.filter(a => a.id !== id));
  };

  const handleDownloadReport = () => {
    // Agrupar por data
    const sortedActivities = [...activities].sort((a, b) => new Date(a.date) - new Date(b.date));
    
    let content = "RELATÓRIO SEMANAL DE ATIVIDADES - DOREMUS\n";
    content += `Gerado em: ${new Date().toLocaleDateString()}\n`;
    content += "--------------------------------------------------\n\n";

    CATEGORIES.forEach(cat => {
      const catActivities = sortedActivities.filter(a => a.category === cat);
      if (catActivities.length > 0) {
        content += `[ ${cat.toUpperCase()} ]\n`;
        catActivities.forEach(act => {
          content += `• ${act.date} | ${act.title}: ${act.description}\n`;
        });
        content += "\n";
      }
    });

    content += "--------------------------------------------------\n";
    content += "Resumo Gerado pelo Math Engine.";

    const element = document.createElement("a");
    const file = new Blob([content], {type: 'text/plain'});
    element.href = URL.createObjectURL(file);
    element.download = `Report_Semanal_Doremus_${new Date().toISOString().split('T')[0]}.txt`;
    document.body.appendChild(element);
    element.click();
    document.body.removeChild(element);
  };

  // --- RENDER ---

  const renderContent = () => {
    switch (activeTab) {
      case 'dashboard':
        return (
          <div className="space-y-6">
            <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
              <Card title="Atividades da Semana" value={totalActivities} subtext="Registradas no sistema" icon={CheckSquare} color="text-blue-600" />
              <Card title="Eficiência Estimada" value="72%" subtext="Baseado em Recorrentes vs Combinados" icon={TrendingUp} color="text-green-600" />
              <Card title="Foco da Semana" value="Reunião" subtext="Categoria predominante" icon={Zap} color="text-amber-600" />
              <Card title="Gargalos" value="2" subtext="Atividades manuais detectadas" icon={AlertCircle} color="text-red-600" />
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
              {/* Pie Chart Dinâmico */}
              <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
                <h3 className="text-lg font-bold text-slate-800 mb-4">Distribuição por Categoria</h3>
                <div className="h-64">
                  <ResponsiveContainer width="100%" height="100%">
                    <PieChart>
                      <Pie
                        data={chartData}
                        cx="50%"
                        cy="50%"
                        innerRadius={60}
                        outerRadius={80}
                        paddingAngle={5}
                        dataKey="value"
                      >
                        {chartData.map((entry, index) => (
                          <Cell key={`cell-${index}`} fill={entry.color} />
                        ))}
                      </Pie>
                      <Tooltip />
                      <Legend verticalAlign="bottom" height={36}/>
                    </PieChart>
                  </ResponsiveContainer>
                </div>
              </div>

              {/* Lista Rápida Recente */}
              <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 overflow-auto">
                <h3 className="text-lg font-bold text-slate-800 mb-4">Últimos Registros</h3>
                <div className="space-y-3">
                  {activities.slice(0, 5).map(act => (
                    <div key={act.id} className="flex items-center justify-between p-3 bg-slate-50 rounded-lg border border-slate-100">
                      <div>
                        <p className="text-sm font-bold text-slate-700">{act.title}</p>
                        <p className="text-xs text-slate-500">{act.category} • {act.date}</p>
                      </div>
                      <span className="w-3 h-3 rounded-full" style={{ backgroundColor: COLORS[act.category] }}></span>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        );
      
      case 'routine':
        return (
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
            {/* Formulário de Registro */}
            <div className="lg:col-span-1">
              <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-200 sticky top-8">
                <SectionHeader title="Nova Atividade" subtitle="Registre para contabilizar no painel" />
                
                <form onSubmit={handleSubmit} className="space-y-4">
                  <div>
                    <label className="block text-xs font-bold text-slate-700 uppercase mb-1">Título da Atividade</label>
                    <input 
                      type="text" 
                      name="title"
                      value={form.title}
                      onChange={handleInputChange}
                      className="w-full p-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-blue-500 outline-none"
                      placeholder="Ex: Relatório Mensal"
                    />
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-700 uppercase mb-1">Categoria</label>
                    <select 
                      name="category"
                      value={form.category}
                      onChange={handleInputChange}
                      className="w-full p-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-blue-500 outline-none bg-white"
                    >
                      {CATEGORIES.map(cat => (
                        <option key={cat} value={cat}>{cat}</option>
                      ))}
                    </select>
                  </div>

                  <div className="grid grid-cols-2 gap-2">
                    <div>
                      <label className="block text-xs font-bold text-slate-700 uppercase mb-1">Data</label>
                      <input 
                        type="date" 
                        name="date"
                        value={form.date}
                        onChange={handleInputChange}
                        className="w-full p-2 border border-slate-300 rounded-lg text-sm"
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-bold text-slate-700 uppercase mb-1">Hora</label>
                      <input 
                        type="time" 
                        name="time"
                        value={form.time}
                        onChange={handleInputChange}
                        className="w-full p-2 border border-slate-300 rounded-lg text-sm"
                      />
                    </div>
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-700 uppercase mb-1">Descrição Detalhada</label>
                    <textarea 
                      name="description"
                      value={form.description}
                      onChange={handleInputChange}
                      rows="3"
                      className="w-full p-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-blue-500 outline-none"
                      placeholder="Descreva o que foi feito..."
                    ></textarea>
                  </div>

                  <button type="submit" className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg flex items-center justify-center gap-2 transition">
                    <PlusCircle className="w-5 h-5" /> Registrar Atividade
                  </button>
                </form>
              </div>
            </div>

            {/* Lista de Registros */}
            <div className="lg:col-span-2 space-y-4">
               <div className="flex justify-between items-center bg-white p-4 rounded-xl border border-slate-100 shadow-sm">
                  <div>
                    <h3 className="font-bold text-slate-800">Histórico da Semana</h3>
                    <p className="text-xs text-slate-500">{activities.length} atividades registradas</p>
                  </div>
                  <button 
                    onClick={handleDownloadReport}
                    className="flex items-center gap-2 px-4 py-2 bg-slate-800 text-white rounded-lg text-sm hover:bg-slate-900 transition"
                  >
                    <Download className="w-4 h-4" /> Exportar Relatório
                  </button>
               </div>

               <div className="space-y-3">
                 {activities.map((item) => (
                   <div key={item.id} className="bg-white p-4 rounded-xl border border-slate-100 shadow-sm flex items-start gap-4 hover:shadow-md transition group">
                     <div className={`w-2 h-full rounded-full self-stretch flex-shrink-0`} style={{ backgroundColor: COLORS[item.category] }}></div>
                     <div className="flex-1">
                       <div className="flex justify-between items-start">
                         <h4 className="font-bold text-slate-800">{item.title}</h4>
                         <span className="text-xs font-medium px-2 py-1 bg-slate-100 text-slate-600 rounded-full">{item.time}</span>
                       </div>
                       <p className="text-sm text-slate-600 mt-1">{item.description}</p>
                       <div className="flex items-center gap-3 mt-3">
                         <span className="text-xs px-2 py-1 rounded bg-slate-50 border border-slate-200 text-slate-500 font-medium">
                           {item.category}
                         </span>
                         <span className="text-xs text-slate-400">{item.date}</span>
                       </div>
                     </div>
                     <button 
                        onClick={() => handleDelete(item.id)}
                        className="text-slate-300 hover:text-red-500 opacity-0 group-hover:opacity-100 transition"
                        title="Remover atividade"
                     >
                       <Trash2 className="w-5 h-5" />
                     </button>
                   </div>
                 ))}
                 
                 {activities.length === 0 && (
                   <div className="text-center py-12 text-slate-400 bg-white rounded-xl border border-dashed border-slate-300">
                     <p>Nenhuma atividade registrada ainda.</p>
                     <p className="text-sm">Use o formulário ao lado para começar.</p>
                   </div>
                 )}
               </div>
            </div>
          </div>
        );

      case 'automation':
        return (
          <div className="space-y-6">
            <SectionHeader title="Math Engine: Sugestões de Automação" subtitle="Baseado na frequência de atividades 'Recorrentes' e 'Combinados'" />
            <div className="bg-slate-900 text-white p-6 rounded-xl">
              <h3 className="font-bold text-lg mb-2">Diagnóstico em Tempo Real</h3>
              <p className="text-slate-300 text-sm leading-relaxed">
                Analista, com base nos seus novos registros, percebo um alto volume na categoria <strong>Recorrentes</strong>. 
                Se você gasta mais de 2h/semana digitando as mesmas descrições, recomendo criarmos templates pré-definidos 
                ou um script que leia sua agenda do Google Calendar e preencha este painel automaticamente.
              </p>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
               <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                  <div className="flex items-center gap-3 mb-4">
                     <BrainCircuit className="w-6 h-6 text-purple-600" />
                     <h3 className="font-bold text-slate-800">Gerador de Bullets Automático</h3>
                  </div>
                  <p className="text-sm text-slate-600 mb-4">
                     Já implementei a lógica de exportação. O próximo passo é conectar com a API do ChatGPT para que ele 
                     resuma as descrições em insights estratégicos, não apenas listas de tarefas.
                  </p>
                  <button className="text-sm text-blue-600 font-bold hover:underline">Ver detalhes técnicos</button>
               </div>
            </div>
          </div>
        );
      
      default:
        return null;
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 flex font-sans text-slate-900">
      {/* Sidebar */}
      <aside className="w-64 bg-slate-900 text-slate-300 flex-shrink-0 hidden md:flex flex-col">
        <div className="p-6 border-b border-slate-800">
          <h1 className="text-2xl font-bold text-white tracking-tight">DOREMUS<span className="text-blue-500">.DATA</span></h1>
          <p className="text-xs text-slate-500 mt-1">Performance B2B & Analytics</p>
        </div>
        
        <nav className="flex-1 p-4 space-y-2">
          <button 
            onClick={() => setActiveTab('dashboard')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition ${activeTab === 'dashboard' ? 'bg-blue-600 text-white' : 'hover:bg-slate-800'}`}
          >
            <LayoutDashboard className="w-5 h-5" />
            <span>Visão Geral</span>
          </button>
          
          <button 
            onClick={() => setActiveTab('routine')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition ${activeTab === 'routine' ? 'bg-blue-600 text-white' : 'hover:bg-slate-800'}`}
          >
            <PlusCircle className="w-5 h-5" />
            <span>Registro & Rotina</span>
          </button>
          
          <button 
            onClick={() => setActiveTab('automation')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition ${activeTab === 'automation' ? 'bg-blue-600 text-white' : 'hover:bg-slate-800'}`}
          >
            <BrainCircuit className="w-5 h-5" />
            <span>Automação & IA</span>
          </button>
        </nav>

        <div className="p-4 border-t border-slate-800">
          <div className="flex items-center gap-3 px-4 py-2">
            <div className="w-8 h-8 rounded-full bg-blue-500 flex items-center justify-center text-white font-bold">A</div>
            <div>
              <p className="text-sm text-white">Analista Dados</p>
              <p className="text-xs text-slate-500">Doremus - Online</p>
            </div>
          </div>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 overflow-auto">
        <header className="bg-white border-b border-slate-200 px-8 py-4 flex justify-between items-center sticky top-0 z-10">
          <h2 className="text-xl font-bold text-slate-800 capitalize">{activeTab === 'dashboard' ? 'Painel de Controle' : 'Registro de Atividades'}</h2>
          <div className="flex items-center gap-4">
            <span className="text-xs font-medium px-3 py-1 bg-green-100 text-green-700 rounded-full">Sistema Ativo</span>
            <button className="p-2 text-slate-500 hover:bg-slate-100 rounded-full">
              <Settings className="w-5 h-5" />
            </button>
          </div>
        </header>

        <div className="p-8">
          {renderContent()}
        </div>
      </main>
    </div>
  );
}
