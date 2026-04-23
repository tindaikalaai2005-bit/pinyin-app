# pinyin-app
App luyện nghe pinyin
import React, { useState, useEffect, useRef } from 'react';
import { Volume2, Volume1, CheckCircle2, XCircle, ArrowRight, BookOpen, Trophy } from 'lucide-react';

// Kho từ vựng mẫu với cấu trúc mới (thêm Hán Việt, Tiếng Anh, Câu ví dụ)
const vocabularyData = [
  // HSK 1
  { 
    hsk: 1, hanzi: "你好", pinyin: "nǐ hǎo", 
    sinoViet: "Nhĩ hảo", vietnamese: "Xin chào", english: "Hello",
    example: { zh: "你好，很高兴认识你。", vi: "Xin chào, rất vui được gặp bạn.", en: "Hello, nice to meet you." }
  },
  { 
    hsk: 1, hanzi: "谢谢", pinyin: "xiè xie", 
    sinoViet: "Tạ tạ", vietnamese: "Cảm ơn", english: "Thank you",
    example: { zh: "谢谢你的帮助。", vi: "Cảm ơn sự giúp đỡ của bạn.", en: "Thank you for your help." }
  },
  { 
    hsk: 1, hanzi: "苹果", pinyin: "píng guǒ", 
    sinoViet: "Bình quả", vietnamese: "Quả táo", english: "Apple",
    example: { zh: "我想买一斤苹果。", vi: "Tôi muốn mua nửa cân táo.", en: "I want to buy half a kilo of apples." }
  },
  { 
    hsk: 1, hanzi: "喜欢", pinyin: "xǐ huan", 
    sinoViet: "Hỉ hoan", vietnamese: "Thích", english: "To like",
    example: { zh: "我喜欢看电影。", vi: "Tôi thích xem phim.", en: "I like watching movies." }
  },
  { 
    hsk: 1, hanzi: "电脑", pinyin: "diàn nǎo", 
    sinoViet: "Điện não", vietnamese: "Máy tính", english: "Computer",
    example: { zh: "这是一台新电脑。", vi: "Đây là một chiếc máy tính mới.", en: "This is a new computer." }
  },

  // HSK 2
  { 
    hsk: 2, hanzi: "帮助", pinyin: "bāng zhù", 
    sinoViet: "Bang trợ", vietnamese: "Giúp đỡ", english: "To help",
    example: { zh: "请帮助我学汉语。", vi: "Xin hãy giúp tôi học tiếng Trung.", en: "Please help me learn Chinese." }
  },
  { 
    hsk: 2, hanzi: "知道", pinyin: "zhī dào", 
    sinoViet: "Tri đạo", vietnamese: "Biết", english: "To know",
    example: { zh: "你知道他去哪儿了吗？", vi: "Bạn có biết anh ấy đi đâu rồi không?", en: "Do you know where he went?" }
  },
  { 
    hsk: 2, hanzi: "觉得", pinyin: "jué de", 
    sinoViet: "Giác đắc", vietnamese: "Cảm thấy", english: "To feel / think",
    example: { zh: "我觉得今天很冷。", vi: "Tôi cảm thấy hôm nay rất lạnh.", en: "I feel it's very cold today." }
  },
  { 
    hsk: 2, hanzi: "问题", pinyin: "wèn tí", 
    sinoViet: "Vấn đề", vietnamese: "Câu hỏi, vấn đề", english: "Question, problem",
    example: { zh: "你有什么问题吗？", vi: "Bạn có câu hỏi nào không?", en: "Do you have any questions?" }
  },
  { 
    hsk: 2, hanzi: "准备", pinyin: "zhǔn bèi", 
    sinoViet: "Chuẩn bị", vietnamese: "Chuẩn bị", english: "To prepare",
    example: { zh: "我正在准备考试。", vi: "Tôi đang chuẩn bị cho kỳ thi.", en: "I am preparing for the exam." }
  },

  // HSK 3
  { 
    hsk: 3, hanzi: "必须", pinyin: "bì xū", 
    sinoViet: "Tất tu", vietnamese: "Bắt buộc, phải", english: "Must",
    example: { zh: "我们必须马上出发。", vi: "Chúng ta phải xuất phát ngay lập tức.", en: "We must leave immediately." }
  },
  { 
    hsk: 3, hanzi: "聪明", pinyin: "cōng ming", 
    sinoViet: "Thông minh", vietnamese: "Thông minh", english: "Smart",
    example: { zh: "这个孩子很聪明。", vi: "Đứa trẻ này rất thông minh.", en: "This child is very smart." }
  },
  { 
    hsk: 3, hanzi: "担心", pinyin: "dān xīn", 
    sinoViet: "Đảm tâm", vietnamese: "Lo lắng", english: "To worry",
    example: { zh: "别担心，一切都会好的。", vi: "Đừng lo lắng, mọi thứ sẽ ổn thôi.", en: "Don't worry, everything will be fine." }
  },
  { 
    hsk: 3, hanzi: "方便", pinyin: "fāng biàn", 
    sinoViet: "Phương tiện", vietnamese: "Thuận tiện", english: "Convenient",
    example: { zh: "这里交通很方便。", vi: "Giao thông ở đây rất thuận tiện.", en: "The transportation here is very convenient." }
  },
  { 
    hsk: 3, hanzi: "环境", pinyin: "huán jìng", 
    sinoViet: "Hoàn cảnh", vietnamese: "Môi trường", english: "Environment",
    example: { zh: "我们要保护环境。", vi: "Chúng ta phải bảo vệ môi trường.", en: "We must protect the environment." }
  },

  // HSK 4
  { 
    hsk: 4, hanzi: "爱情", pinyin: "ài qíng", 
    sinoViet: "Ái tình", vietnamese: "Tình yêu", english: "Love",
    example: { zh: "这是一部关于爱情的电影。", vi: "Đây là một bộ phim về tình yêu.", en: "This is a movie about love." }
  },
  { 
    hsk: 4, hanzi: "安排", pinyin: "ān pái", 
    sinoViet: "An bài", vietnamese: "Sắp xếp", english: "To arrange",
    example: { zh: "我已经安排好明天的会议了。", vi: "Tôi đã sắp xếp xong cuộc họp ngày mai rồi.", en: "I have arranged tomorrow's meeting." }
  },
  { 
    hsk: 4, hanzi: "保证", pinyin: "bǎo zhèng", 
    sinoViet: "Bảo chứng", vietnamese: "Đảm bảo", english: "To guarantee",
    example: { zh: "我保证按时完成任务。", vi: "Tôi đảm bảo sẽ hoàn thành nhiệm vụ đúng hạn.", en: "I guarantee to complete the task on time." }
  },
  { 
    hsk: 4, hanzi: "成功", pinyin: "chéng gōng", 
    sinoViet: "Thành công", vietnamese: "Thành công", english: "Success / to succeed",
    example: { zh: "只要努力，就一定会成功。", vi: "Chỉ cần nỗ lực, nhất định sẽ thành công.", en: "As long as you work hard, you will definitely succeed." }
  },
  { 
    hsk: 4, hanzi: "诚实", pinyin: "chéng shí", 
    sinoViet: "Thành thực", vietnamese: "Thành thật, trung thực", english: "Honest",
    example: { zh: "他是一个诚实的人。", vi: "Anh ấy là một người trung thực.", en: "He is an honest person." }
  }
];

export default function App() {
  const [levelFilter, setLevelFilter] = useState("all");
  const [currentWord, setCurrentWord] = useState(null);
  const [userInput, setUserInput] = useState("");
  const [isAnswered, setIsAnswered] = useState(false);
  const [isCorrect, setIsCorrect] = useState(false);
  const [score, setScore] = useState(0);
  const [streak, setStreak] = useState(0);
  const inputRef = useRef(null);

  // Chọn một từ ngẫu nhiên dựa trên bộ lọc
  const pickRandomWord = () => {
    let filteredList = vocabularyData;
    if (levelFilter !== "all") {
      filteredList = vocabularyData.filter(word => word.hsk === parseInt(levelFilter));
    }
    const randomIndex = Math.floor(Math.random() * filteredList.length);
    setCurrentWord(filteredList[randomIndex]);
    setUserInput("");
    setIsAnswered(false);
    setIsCorrect(false);
    
    // Tự động focus vào ô input sau khi chuyển từ
    setTimeout(() => {
      if(inputRef.current) inputRef.current.focus();
    }, 100);
  };

  // Hàm đọc Audio
  const playAudio = (speed = 1.0) => {
    if (!currentWord) return;
    
    // Hủy các giọng đọc trước đó nếu có
    window.speechSynthesis.cancel();
    
    const utterance = new SpeechSynthesisUtterance(currentWord.hanzi);
    utterance.lang = 'zh-CN';
    utterance.rate = speed; 
    window.speechSynthesis.speak(utterance);
  };

  // Khởi tạo từ đầu tiên khi load app hoặc đổi level
  useEffect(() => {
    pickRandomWord();
  }, [levelFilter]);

  // Chuẩn hóa pinyin: Xóa dấu thanh điệu, dấu cách, đưa về chữ thường
  const normalizePinyin = (str) => {
    if (!str) return "";
    return str
      .toLowerCase()
      .normalize("NFD")
      .replace(/[\u0300-\u036f]/g, "")
      .replace(/[^a-z]/g, "");
  };

  const handleCheck = () => {
    if (!userInput.trim() || isAnswered) return;

    const normalizedInput = normalizePinyin(userInput);
    const normalizedTarget = normalizePinyin(currentWord.pinyin);

    const correct = normalizedInput === normalizedTarget;
    setIsCorrect(correct);
    setIsAnswered(true);

    if (correct) {
      setScore(prev => prev + 1);
      setStreak(prev => prev + 1);
    } else {
      setStreak(0);
    }
  };

  const handleKeyDown = (e) => {
    if (e.key === 'Enter') {
      if (isAnswered) {
        pickRandomWord();
      } else {
        handleCheck();
      }
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 text-slate-800 font-sans p-4 flex flex-col items-center">
      {/* Header */}
      <header className="w-full max-w-2xl flex flex-col sm:flex-row justify-between items-center bg-white p-4 rounded-2xl shadow-sm mb-6 mt-4 border border-slate-100">
        <div className="flex items-center gap-3 mb-4 sm:mb-0">
          <div className="bg-indigo-100 p-2 rounded-xl text-indigo-600">
            <BookOpen size={24} />
          </div>
          <div>
            <h1 className="text-xl font-bold text-slate-800">Luyện nghe Pinyin</h1>
            <p className="text-sm text-slate-500">Từ vựng HSK 1 đến HSK 4</p>
          </div>
        </div>

        <div className="flex items-center gap-4">
          <div className="flex items-center gap-2 bg-amber-50 px-4 py-2 rounded-xl text-amber-700 font-semibold border border-amber-100">
            <Trophy size={18} />
            <span>Điểm: {score}</span>
            <span className="text-amber-400 mx-1">|</span>
            <span>Chuỗi: {streak}🔥</span>
          </div>
        </div>
      </header>

      {/* Main Card */}
      <main className="w-full max-w-2xl bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100 mb-8">
        
        {/* Settings Bar */}
        <div className="bg-slate-100/50 p-4 border-b border-slate-100 flex justify-between items-center">
          <span className="font-medium text-slate-600 text-sm">Chọn cấp độ:</span>
          <select 
            className="bg-white border border-slate-200 text-slate-700 text-sm rounded-lg focus:ring-indigo-500 focus:border-indigo-500 block p-2 cursor-pointer outline-none"
            value={levelFilter}
            onChange={(e) => setLevelFilter(e.target.value)}
          >
            <option value="all">Tất cả (HSK 1-4)</option>
            <option value="1">HSK 1</option>
            <option value="2">HSK 2</option>
            <option value="3">HSK 3</option>
            <option value="4">HSK 4</option>
          </select>
        </div>

        {/* Content Area */}
        <div className="p-4 sm:p-8 flex flex-col items-center">
          
          {/* Audio Controls */}
          <div className="flex gap-4 mb-8 mt-2">
            <button 
              onClick={() => playAudio(0.8)}
              className="group flex flex-col items-center justify-center w-20 h-20 sm:w-24 sm:h-24 bg-indigo-500 hover:bg-indigo-600 text-white rounded-full shadow-lg shadow-indigo-200 transition-all active:scale-95"
              title="Nghe tốc độ thường"
            >
              <Volume2 size={32} className="group-hover:scale-110 transition-transform" />
              <span className="text-[10px] sm:text-xs mt-1 font-medium opacity-90">Bình thường</span>
            </button>

            <button 
              onClick={() => playAudio(0.5)}
              className="flex flex-col items-center justify-center w-14 h-14 sm:w-16 sm:h-16 bg-slate-100 hover:bg-slate-200 text-slate-600 rounded-full shadow-sm transition-all active:scale-95 self-end mb-1 sm:mb-2"
              title="Nghe chậm"
            >
              <Volume1 size={20} />
              <span className="text-[9px] sm:text-[10px] mt-1 font-medium">Chậm</span>
            </button>
          </div>

          <p className="text-slate-400 text-sm mb-4">Gõ pinyin không cần dấu thanh (VD: <em>ni hao</em>)</p>
          
          {/* Input Area */}
          <div className="w-full max-w-sm relative">
            <input 
              ref={inputRef}
              type="text" 
              value={userInput}
              onChange={(e) => setUserInput(e.target.value)}
              onKeyDown={handleKeyDown}
              disabled={isAnswered}
              placeholder="Nhập pinyin của bạn..."
              className={`w-full text-center text-xl sm:text-2xl p-4 border-2 rounded-2xl outline-none transition-all ${
                isAnswered 
                  ? isCorrect 
                    ? "border-emerald-400 bg-emerald-50 text-emerald-800" 
                    : "border-rose-400 bg-rose-50 text-rose-800"
                  : "border-slate-200 focus:border-indigo-400 focus:ring-4 focus:ring-indigo-100 text-slate-800"
              }`}
            />
            {isAnswered && (
              <div className="absolute right-4 top-1/2 -translate-y-1/2">
                {isCorrect ? <CheckCircle2 className="text-emerald-500" size={28} /> : <XCircle className="text-rose-500" size={28} />}
              </div>
            )}
          </div>

          {/* Action Button */}
          {!isAnswered ? (
            <button 
              onClick={handleCheck}
              disabled={!userInput.trim()}
              className="mt-6 bg-indigo-600 hover:bg-indigo-700 disabled:bg-slate-300 disabled:cursor-not-allowed text-white font-semibold py-3 px-12 rounded-xl transition-colors shadow-md w-full max-w-sm"
            >
              Kiểm tra (Enter)
            </button>
          ) : (
            <button 
              onClick={pickRandomWord}
              className="mt-6 bg-slate-800 hover:bg-slate-900 text-white font-semibold py-3 px-12 rounded-xl transition-colors shadow-md flex items-center justify-center gap-2 w-full max-w-sm"
            >
              Từ tiếp theo <ArrowRight size={20} />
            </button>
          )}

          {/* Flashcard Result */}
          {isAnswered && currentWord && (
            <div className={`mt-8 w-full max-w-md p-6 rounded-3xl shadow-sm border ${isCorrect ? 'border-emerald-200 bg-emerald-50/30' : 'border-rose-200 bg-rose-50/30'} animate-in fade-in slide-in-from-bottom-4 duration-500`}>
              <div className="text-center relative">
                
                {/* Badge HSK */}
                <div className="absolute -top-3 -right-2 bg-indigo-100 text-indigo-700 text-xs font-bold px-3 py-1 rounded-full border border-indigo-200">
                  HSK {currentWord.hsk}
                </div>

                <span className="block text-sm font-medium text-slate-500 mb-2">
                  {isCorrect ? '🎉 Tuyệt vời! Đáp án là:' : '💡 Đáp án đúng là:'}
                </span>
                
                {/* Main Word */}
                <div className="text-6xl font-bold text-slate-800 mb-2 tracking-wide">{currentWord.hanzi}</div>
                <div className="text-2xl text-indigo-600 font-semibold tracking-widest mb-2">{currentWord.pinyin}</div>
                <div className="text-sm text-slate-500 font-medium mb-4">
                  Hán Việt: <span className="text-slate-800">{currentWord.sinoViet}</span>
                </div>
                
                {/* Meanings Grid */}
                <div className="grid grid-cols-2 gap-3 mb-5">
                  <div className="bg-white p-3 rounded-xl border border-slate-100 shadow-sm flex flex-col justify-center">
                    <div className="text-[10px] uppercase tracking-wider text-slate-400 mb-1">Tiếng Việt</div>
                    <div className="text-sm font-bold text-slate-700">{currentWord.vietnamese}</div>
                  </div>
                  <div className="bg-white p-3 rounded-xl border border-slate-100 shadow-sm flex flex-col justify-center">
                    <div className="text-[10px] uppercase tracking-wider text-slate-400 mb-1">English</div>
                    <div className="text-sm font-bold text-slate-700">{currentWord.english}</div>
                  </div>
                </div>

                {/* Example Sentence */}
                {currentWord.example && (
                  <div className="text-left bg-white p-4 rounded-xl border border-slate-100 shadow-sm relative overflow-hidden">
                    <div className="absolute left-0 top-0 bottom-0 w-1 bg-indigo-400"></div>
                    <div className="text-base font-medium text-slate-800 mb-2">{currentWord.example.zh}</div>
                    <div className="text-sm text-slate-600 mb-1 flex gap-2">
                      <span className="text-slate-400 font-semibold select-none">VI</span>
                      <span>{currentWord.example.vi}</span>
                    </div>
                    <div className="text-sm text-slate-500 flex gap-2">
                      <span className="text-slate-400 font-semibold select-none">EN</span>
                      <span className="italic">{currentWord.example.en}</span>
                    </div>
                  </div>
                )}
              </div>
            </div>
          )}

        </div>
      </main>
      
    </div>
  );
}
