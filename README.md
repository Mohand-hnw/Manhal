import React, { useState, useEffect } from 'react';
import { Eye, Moon, Sun, Palette, Lock, Edit3, Save, X } from 'lucide-react';

const App = () => {
  const [theme, setTheme] = useState('white');
  const [password, setPassword] = useState('');
  const [showAdminPanel, setShowAdminPanel] = useState(false);
  const [currentNovel, setCurrentNovel] = useState(null);
  const [showPreReading, setShowPreReading] = useState(false);
  const [adminPassword, setAdminPassword] = useState('Admin123');
  const [novels, setNovels] = useState([
    {
      id: 1,
      title: "صمت الورود",
      content: "في زاوية هادئة من المدينة، عاشت وردة بيضاء تتحدث لغة الصمت. كانت تراقب العالم من نافذتها الصغيرة، ترى الناس يمرون بسرعة دون أن يلاحظوا جمال اللحظة التي يعيشونها. ذات يوم، قررت أن تكتب رسائل صغيرة وتلقيها من نافذتها، ربما يلتقط أحدهم رسالة ويتأمل فيها للحظة...",
      reflection: "الصمت ليس فراغاً، بل لغةٌ أعمق من الكلمات.",
      advice: "خذ لحظة اليوم لتتأمل في شيء بسيط حولك."
    },
    {
      id: 2,
      title: "أحلام المطر",
      content: "كان المطر يهطل بغزارة على المدينة، وكل قطرة تحمل حلمًا صغيرًا. طفلة صغيرة وقفت تحت المطر تمد يديها إلى السماء، تسأل: 'هل يمكنني أن أمسك حلمًا؟' أجابها المطر: 'الأحلام لا تُمسك، بل تُعاش.' ومنذ ذلك اليوم، بدأت الطفلة تكتب كل حلم يخطر ببالها على ورقة صغيرة...",
      reflection: "الأحلام كالقطرات، تتساقط لتزرع الأمل في التربة الجافة.",
      advice: "لا تخشَ أن تحلم، فالعالم يحتاج إلى أحلامك."
    }
  ]);
  const [newNovel, setNewNovel] = useState({
    title: '',
    content: '',
    reflection: '',
    advice: ''
  });
  const [editingNovel, setEditingNovel] = useState(null);

  const themeClasses = {
    white: 'bg-white text-gray-800',
    black: 'bg-gray-900 text-gray-100',
    neon: 'bg-gradient-to-br from-gray-900 via-blue-900 to-purple-900 text-cyan-100'
  };

  const handleLogin = () => {
    if (password === adminPassword) {
      setShowAdminPanel(true);
      setPassword('');
    }
  };

  const handleAddNovel = () => {
    if (newNovel.title.trim()) {
      const novel = {
        id: Date.now(),
        ...newNovel
      };
      setNovels([...novels, novel]);
      setNewNovel({ title: '', content: '', reflection: '', advice: '' });
    }
  };

  const handleUpdateNovel = () => {
    if (editingNovel && editingNovel.title.trim()) {
      setNovels(novels.map(novel => 
        novel.id === editingNovel.id ? editingNovel : novel
      ));
      setEditingNovel(null);
    }
  };

  const handleDeleteNovel = (id) => {
    setNovels(novels.filter(novel => novel.id !== id));
  };

  const handleStartReading = (novel) => {
    setCurrentNovel(novel);
    setShowPreReading(true);
  };

  const handleContinueReading = () => {
    setShowPreReading(false);
  };

  const getNeonStyle = () => {
    if (theme === 'neon') {
      return {
        textShadow: '0 0 10px #00ffff, 0 0 20px #00ffff, 0 0 30px #00ffff',
        color: '#00ffff'
      };
    }
    return {};
  };

  return (
    <div className={`min-h-screen transition-all duration-500 ${themeClasses[theme]}`}>
      {/* Header with Signature */}
      <header className="fixed top-0 right-0 p-4 z-50">
        <div 
          className={`font-bold text-lg tracking-wider ${theme === 'neon' ? 'text-cyan-300' : theme === 'black' ? 'text-purple-400' : 'text-purple-600'}`}
          style={getNeonStyle()}
        >
          HÆÑØŒÊ
        </div>
      </header>

      {/* Theme Selector */}
      <div className="fixed top-4 left-4 z-40 flex space-x-2">
        <button 
          onClick={() => setTheme('white')}
          className={`p-2 rounded-full ${theme === 'white' ? 'ring-2 ring-purple-500' : ''}`}
          title="وضع النهار"
        >
          <Sun className="w-5 h-5 text-yellow-600" />
        </button>
        <button 
          onClick={() => setTheme('black')}
          className={`p-2 rounded-full ${theme === 'black' ? 'ring-2 ring-purple-500' : ''}`}
          title="وضع الليل"
        >
          <Moon className="w-5 h-5 text-gray-300" />
        </button>
        <button 
          onClick={() => setTheme('neon')}
          className={`p-2 rounded-full ${theme === 'neon' ? 'ring-2 ring-cyan-400' : ''}`}
          title="وضع نيون"
        >
          <Palette className="w-5 h-5 text-cyan-400" />
        </button>
      </div>

      {/* Admin Login Button */}
      {!showAdminPanel && (
        <div className="fixed bottom-4 left-4 z-40">
          <button 
            onClick={() => setShowAdminPanel(true)}
            className="p-3 bg-purple-600 hover:bg-purple-700 rounded-full text-white shadow-lg transition-transform hover:scale-110"
            title="لوحة الإدارة"
          >
            <Lock className="w-5 h-5" />
          </button>
        </div>
      )}

      {/* Pre-Reading Modal */}
      {showPreReading && currentNovel && (
        <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
          <div className={`max-w-2xl w-full p-8 rounded-2xl shadow-2xl ${theme === 'neon' ? 'bg-gray-800 border border-cyan-400' : theme === 'black' ? 'bg-gray-800' : 'bg-white'}`}>
            <div className="text-center mb-8">
              <h2 className="text-2xl font-bold mb-4">قف تأمل 🖐🏻💜</h2>
              <div className={`text-lg italic mb-6 ${theme === 'neon' ? 'text-cyan-300' : theme === 'black' ? 'text-purple-300' : 'text-purple-600'}`}>
                "{currentNovel.reflection}"
              </div>
              <div className={`text-md ${theme === 'neon' ? 'text-cyan-200' : theme === 'black' ? 'text-gray-300' : 'text-gray-700'}`}>
                <strong>نصيحة:</strong> {currentNovel.advice}
              </div>
            </div>
            <div className="flex justify-center space-x-4">
              <button 
                onClick={() => setShowPreReading(false)}
                className="px-6 py-2 bg-purple-600 hover:bg-purple-700 text-white rounded-lg transition-colors"
              >
                ابدأ القراءة
              </button>
              <button 
                onClick={() => {
                  setShowPreReading(false);
                  setCurrentNovel(null);
                }}
                className="px-6 py-2 bg-gray-500 hover:bg-gray-600 text-white rounded-lg transition-colors"
              >
                رجوع
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Main Content */}
      <main className="pt-20 pb-20 px-4">
        <div className="max-w-4xl mx-auto">
          <div className="text-center mb-12">
            <h1 className="text-4xl md:text-6xl font-bold mb-4 bg-gradient-to-r from-purple-600 to-pink-600 bg-clip-text text-transparent">
              قف تأمل 🖐🏻💜
            </h1>
            <p className={`text-lg max-w-2xl mx-auto ${theme === 'neon' ? 'text-cyan-200' : theme === 'black' ? 'text-gray-300' : 'text-gray-600'}`}>
              منصة أدبية رقمية متخصصة في نشر الروايات والخواطر بأسلوب عصري يجمع بين الجمال البصري وعمق المحتوى
            </p>
          </div>

          {/* Novels Grid */}
          <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            {novels.map((novel) => (
              <div 
                key={novel.id}
                className={`p-6 rounded-xl shadow-lg cursor-pointer transition-transform hover:scale-105 ${
                  theme === 'neon' ? 'bg-gray-800 border border-cyan-400' : 
                  theme === 'black' ? 'bg-gray-800' : 'bg-white'
                }`}
                onClick={() => handleStartReading(novel)}
              >
                <div className="flex items-start justify-between mb-4">
                  <h3 className={`text-xl font-bold ${theme === 'neon' ? 'text-cyan-300' : theme === 'black' ? 'text-purple-300' : 'text-purple-600'}`}>
                    {novel.title}
                  </h3>
                  {showAdminPanel && (
                    <button 
                      onClick={(e) => {
                        e.stopPropagation();
                        setEditingNovel(novel);
                      }}
                      className="text-purple-600 hover:text-purple-800"
                    >
                      <Edit3 className="w-4 h-4" />
                    </button>
                  )}
                </div>
                <p className={`line-clamp-3 ${theme === 'neon' ? 'text-cyan-200' : theme === 'black' ? 'text-gray-300' : 'text-gray-700'}`}>
                  {novel.content.substring(0, 150)}...
                </p>
                <div className="mt-4 flex items-center text-sm">
                  <Eye className="w-4 h-4 mr-2" />
                  <span>{theme === 'neon' ? 'cyan-200' : theme === 'black' ? 'gray-400' : 'gray-500'}</span>
                </div>
              </div>
            ))}
          </div>
        </div>
      </main>

      {/* Admin Panel */}
      {showAdminPanel && (
        <div className="fixed inset-0 bg-black bg-opacity-75 flex items-center justify-center p-4 z-50">
          <div className={`w-full max-w-4xl max-h-[90vh] overflow-y-auto p-6 rounded-2xl ${
            theme === 'neon' ? 'bg-gray-800 border border-cyan-400' : 
            theme === 'black' ? 'bg-gray-800' : 'bg-white'
          }`}>
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-2xl font-bold">لوحة الإدارة</h2>
              <button 
                onClick={() => {
                  setShowAdminPanel(false);
                  setEditingNovel(null);
                }}
                className="p-2 hover:bg-gray-200 rounded-full"
              >
                <X className="w-6 h-6" />
              </button>
            </div>

            {!editingNovel ? (
              <>
                {/* Password Change */}
                <div className="mb-8 p-4 border rounded-lg">
                  <h3 className="text-lg font-semibold mb-4">تغيير كلمة المرور</h3>
                  <div className="flex space-x-2">
                    <input
                      type="password"
                      placeholder="كلمة المرور الحالية"
                      value={password}
                      onChange={(e) => setPassword(e.target.value)}
                      className="flex-1 p-2 border rounded"
                    />
                    <button 
                      onClick={handleLogin}
                      className="px-4 py-2 bg-purple-600 text-white rounded hover:bg-purple-700"
                    >
                      تغيير
                    </button>
                  </div>
                </div>

                {/* Add New Novel */}
                <div className="mb-8 p-4 border rounded-lg">
                  <h3 className="text-lg font-semibold mb-4">إضافة رواية جديدة</h3>
                  <div className="space-y-4">
                    <input
                      type="text"
                      placeholder="اسم الرواية"
                      value={newNovel.title}
                      onChange={(e) => setNewNovel({...newNovel, title: e.target.value})}
                      className="w-full p-2 border rounded"
                    />
                    <textarea
                      placeholder="نص الرواية الكامل"
                      value={newNovel.content}
                      onChange={(e) => setNewNovel({...newNovel, content: e.target.value})}
                      className="w-full p-2 border rounded h-32"
                    />
                    <input
                      type="text"
                      placeholder="خاطرة خاصة بالرواية"
                      value={newNovel.reflection}
                      onChange={(e) => setNewNovel({...newNovel, reflection: e.target.value})}
                      className="w-full p-2 border rounded"
                    />
                    <input
                      type="text"
                      placeholder="نصيحة مرتبطة بمضمون الرواية"
                      value={newNovel.advice}
                      onChange={(e) => setNewNovel({...newNovel, advice: e.target.value})}
                      className="w-full p-2 border rounded"
                    />
                    <button 
                      onClick={handleAddNovel}
                      className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 flex items-center"
                    >
                      <Save className="w-4 h-4 mr-2" />
                      إضافة الرواية
                    </button>
                  </div>
                </div>

                {/* Manage Existing Novels */}
                <div>
                  <h3 className="text-lg font-semibold mb-4">إدارة الروايات</h3>
                  <div className="space-y-4">
                    {novels.map((novel) => (
                      <div key={novel.id} className="p-4 border rounded flex justify-between items-center">
                        <span className="font-medium">{novel.title}</span>
                        <div className="space-x-2">
                          <button 
                            onClick={() => setEditingNovel(novel)}
                            className="px-3 py-1 bg-blue-600 text-white rounded text-sm"
                          >
                            تعديل
                          </button>
                          <button 
                            onClick={() => handleDeleteNovel(novel.id)}
                            className="px-3 py-1 bg-red-600 text-white rounded text-sm"
                          >
                            حذف
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              </>
            ) : (
              /* Edit Novel Form */
              <div className="p-4 border rounded-lg">
                <h3 className="text-lg font-semibold mb-4">تعديل الرواية</h3>
                <div className="space-y-4">
                  <input
                    type="text"
                    placeholder="اسم الرواية"
                    value={editingNovel.title}
                    onChange={(e) => setEditingNovel({...editingNovel, title: e.target.value})}
                    className="w-full p-2 border rounded"
                  />
                  <textarea
                    placeholder="نص الرواية الكامل"
                    value={editingNovel.content}
                    onChange={(e) => setEditingNovel({...editingNovel, content: e.target.value})}
                    className="w-full p-2 border rounded h-32"
                  />
                  <input
                    type="text"
                    placeholder="خاطرة خاصة بالرواية"
                    value={editingNovel.reflection}
                    onChange={(e) => setEditingNovel({...editingNovel, reflection: e.target.value})}
                    className="w-full p-2 border rounded"
                  />
                  <input
                    type="text"
                    placeholder="نصيحة مرتبطة بمضمون الرواية"
                    value={editingNovel.advice}
                    onChange={(e) => setEditingNovel({...editingNovel, advice: e.target.value})}
                    className="w-full p-2 border rounded"
                  />
                  <div className="flex space-x-2">
                    <button 
                      onClick={handleUpdateNovel}
                      className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 flex items-center"
                    >
                      <Save className="w-4 h-4 mr-2" />
                      حفظ التعديلات
                    </button>
                    <button 
                      onClick={() => setEditingNovel(null)}
                      className="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700"
                    >
                      إلغاء
                    </button>
                  </div>
                </div>
              </div>
            )}
          </div>
        </div>
      )}

      {/* Reading View */}
      {currentNovel && !showPreReading && (
        <div className="fixed inset-0 bg-black bg-opacity-90 flex items-center justify-center p-4 z-50">
          <div className="w-full max-w-4xl max-h-[90vh] overflow-y-auto p-8 bg-white rounded-2xl">
            <div className="flex justify-between items-center mb-6">
              <h1 className="text-3xl font-bold text-purple-600">{currentNovel.title}</h1>
              <button 
                onClick={() => setCurrentNovel(null)}
                className="p-2 hover:bg-gray-200 rounded-full"
              >
                <X className="w-6 h-6" />
              </button>
            </div>
            <div className="prose prose-lg max-w-none">
              <p className="whitespace-pre-line leading-relaxed text-gray-800">
                {currentNovel.content}
              </p>
            </div>
          </div>
        </div>
      )}
    </div>
  );
};

export default App;

# Manhal
مستودع
