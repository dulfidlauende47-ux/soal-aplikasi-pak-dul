# soal-aplikasi-pak-dul
aplikasi
import React, { useState, useRef } from 'react';
import { BookOpen, Calculator, Save, Printer, RefreshCw, Settings, CheckCircle, FileText, List, Award, Download, BarChart, Edit3, Grid, AlignLeft } from 'lucide-react';

export default function App() {
  const [apiKey, setApiKey] = useState('');
  const [showSettings, setShowSettings] = useState(true);
  const [topic, setTopic] = useState('');
  const [subject, setSubject] = useState('IPAS');
  const [grade, setGrade] = useState('6');
  const [difficulty, setDifficulty] = useState('Campuran');
  const [questionCount, setQuestionCount] = useState(10); 
  const [questionType, setQuestionType] = useState('Pilihan Ganda');
  const [examType, setExamType] = useState('Latihan Soal'); 
  
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [error, setError] = useState('');
  const [activeTab, setActiveTab] = useState('soal');

  // Prompt engineering untuk Gemini
  const generatePrompt = (topic, subject, grade, difficulty, count, type, examType) => {
    let difficultyInstruction = "";
    if (difficulty === "Mudah") difficultyInstruction = "Level Kognitif L1 (Mengingat/Finding Info). Siswa hanya perlu menemukan informasi tersurat dalam teks.";
    else if (difficulty === "Sedang") difficultyInstruction = "Level Kognitif L2 (Memahami/Interpreting). Siswa perlu menyimpulkan atau menghubungkan informasi dalam teks.";
    else if (difficulty === "Sulit") difficultyInstruction = "Level Kognitif L3 (Mengevaluasi/Reflecting). Siswa perlu menganalisis atau memprediksi berdasarkan data teks.";
    else difficultyInstruction = "Variasi tingkat kesulitan proporsional.";

    let examContext = "";
    if (examType === "Latihan Soal") examContext = "Konteks: Latihan fokus pada penguatan literasi membaca.";
    else if (examType === "Ulangan Harian") examContext = "Konteks: Evaluasi pemahaman bab.";
    else if (examType === "Ujian Tengah Semester") examContext = "Konteks: Evaluasi tengah semester.";
    else if (examType === "Ujian Akhir Semester") examContext = "Konteks: Evaluasi akhir semester.";

    // Instruksi Khusus per Bentuk Soal
    let typeInstruction = "";
    if (type === "Pilihan Ganda") {
      typeInstruction = "Format pilihan ganda standar (A, B, C, D). Hanya 1 jawaban benar.";
    } else if (type === "Pilihan Ganda Kompleks") {
      typeInstruction = "Format Pilihan Ganda Kompleks. Jawaban benar bisa lebih dari satu. Berikan opsi A, B, C, D.";
    } else if (type === "Menjodohkan") {
      typeInstruction = "Format Menjodohkan. SYARAT MUTLAK: Buat TEPAT 4 butir pernyataan dan 4 respon jawaban pasangannya. Array 'pilihan' HARUS berisi TEPAT 8 string. 4 string pertama adalah Pernyataan, 4 string berikutnya adalah Jawaban. PENTING: ACAKLAH urutan 4 string Jawaban (index 4-7) agar TIDAK SEJAJAR dengan pernyataannya. Sesuaikan 'kunci' dengan pasangan yang benar.";
    } else if (type === "Isian Singkat") {
      typeInstruction = "Format Isian Singkat. Tidak perlu array 'pilihan' (kosongkan []). Jawaban harus singkat (1-3 kata) dan ada di dalam teks.";
    } else if (type === "Uraian") {
      typeInstruction = "Format Uraian/Esai. Tidak perlu array 'pilihan' (kosongkan []). Jawaban berupa penjelasan lengkap berdasarkan teks.";
    } else {
      typeInstruction = "Buatlah CAMPURAN dari berbagai bentuk soal (PG, PG Kompleks, Isian, dll) dalam satu paket.";
    }

    return `
      Bertindaklah sebagai guru senior SD dan ahli literasi (AKM). Buatkan soal ${examType}:
      Kelas: ${grade} SD
      Mapel: ${subject}
      Topik: ${topic}
      Tingkat: ${difficulty}
      Jumlah Soal: ${count}
      Bentuk Soal: ${type}
      ${examContext}

      Output WAJIB JSON Valid (tanpa markdown):
      {
        "kisi_kisi": [
          { "no": 1, "standar": "...", "kompetensi": "...", "tujuan_pembelajaran": "...", "indikator": "...", "level_kognitif": "L1/L2/L3", "bentuk_soal": "${type}", "nomor_soal": "1" }
        ],
        "soal": [
          {
            "id": 1,
            "kategori": "Literasi/Numerasi",
            "bentuk": "${type === 'Campuran' ? 'Pilihan Ganda/Uraian/dll' : type}",
            "stimulus": "Teks/Data...",
            "pertanyaan": "...",
            "pilihan": ["A. ...", "B. ..."], // Untuk Menjodohkan: WAJIB Isi TEPAT 8 item (4 pernyataan + 4 jawaban acak)
            "kunci": "..."
          }
        ]
      }

      Syarat UTAMA (High Priority):
      1. Total ${count} soal.
      2. LITERASI: Wajib menyertakan STIMULUS berupa teks bacaan, cerita pendek, atau artikel informatif (50-100 kata).
         - PERTANYAAN HARUS BERDASARKAN TEKS TERSEBUT.
         - JANGAN buat pertanyaan pengetahuan umum yang lepas dari teks.
         - Siswa harus membaca teks untuk menemukan jawabannya.
      3. NUMERASI: Wajib menyertakan STIMULUS berupa data, tabel sederhana, grafik, atau skenario cerita yang mengandung angka.
         - Pertanyaan harus meminta siswa mengolah/menghitung data tersebut.
      4. ${difficultyInstruction}
      5. ${typeInstruction}
      6. Bahasa sesuai anak SD kelas ${grade}.
      7. Pada tabel kisi-kisi, pastikan kolom "nomor_soal" diisi sesuai urutan soal yang relevan.
    `;
  };

  const handleGenerate = async () => {
    if (!apiKey) { setError("Masukkan API Key dulu."); setShowSettings(true); return; }
    if (!topic) { setError("Masukkan topik."); return; }

    setLoading(true);
    setError('');
    setResult(null);

    try {
      const prompt = generatePrompt(topic, subject, grade, difficulty, questionCount, questionType, examType);
      
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }],
          generationConfig: { responseMimeType: "application/json" }
        }),
      });

      if (!response.ok) throw new Error(response.statusText);

      const data = await response.json();
      const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
      if (text) {
        setResult(JSON.parse(text));
        setActiveTab('soal');
      } else {
        throw new Error("No data generated");
      }
    } catch (err) {
      setError("Gagal: " + err.message);
    } finally {
      setLoading(false);
    }
  };

  // Demo Data
  const loadDemoData = () => {
    setResult({
      kisi_kisi: [
        { no: 1, standar: "Literasi Membaca", kompetensi: "Menemukan Informasi", tujuan_pembelajaran: "Siswa dapat mengidentifikasi informasi tersurat", indikator: "Disajikan teks tentang ASEAN, siswa dapat menyebutkan tanggal berdirinya", level_kognitif: "L1", bentuk_soal: "Pilihan Ganda", nomor_soal: "1" },
        { no: 2, standar: "Numerasi", kompetensi: "Analisis Data", tujuan_pembelajaran: "Siswa dapat membandingkan data", indikator: "Disajikan data panen, siswa menghitung selisih", level_kognitif: "L2", bentuk_soal: "Isian Singkat", nomor_soal: "2" }
      ],
      soal: [
        {
          id: 1, kategori: "Literasi", bentuk: "Pilihan Ganda",
          stimulus: "ASEAN didirikan pada tanggal 8 Agustus 1967 di Bangkok, Thailand. Lima negara pendiri yaitu Indonesia, Malaysia, Filipina, Singapura, dan Thailand. Deklarasi yang ditandatangani disebut Deklarasi Bangkok.", 
          pertanyaan: "Berdasarkan teks bacaan di atas, di kota manakah ASEAN didirikan?",
          pilihan: ["A. Jakarta", "B. Kuala Lumpur", "C. Bangkok", "D. Manila"], kunci: "C. Bangkok"
        },
        {
          id: 2, kategori: "Numerasi", bentuk: "Isian Singkat",
          stimulus: "Pak Budi memanen buah di kebunnya. Hasil panen Mangga adalah 50 kg, sedangkan Jeruk 35 kg.", 
          pertanyaan: "Berapakah selisih berat panen Mangga dan Jeruk Pak Budi berdasarkan data tersebut?",
          pilihan: [], kunci: "15 kg"
        }
      ]
    });
    setTopic("Demo Mode");
    setActiveTab('soal');
  };

  const handlePrint = () => window.print();

  const handleDownloadWord = () => {
    if (!result) return;

    // Logic untuk membuat konten HTML soal yang lebih rapi di Word
    const soalContent = result.soal.map((item, i) => {
        let optionsHtml = '';
        const b = item.bentuk || questionType;

        if (b === 'Menjodohkan' && item.pilihan && item.pilihan.length >= 2) {
            // Format Tabel untuk Menjodohkan dengan PEMISAHAN 4 KOLOM
            const half = Math.ceil(item.pilihan.length / 2);
            const left = item.pilihan.slice(0, half);
            const right = item.pilihan.slice(half);
            
            let rows = '';
            for(let r=0; r < left.length; r++) {
                // HAPUS penomoran 1,2,3 dan a,b,c
                rows += `
                <tr>
                    <td style="padding:5px; border-bottom:1px solid #ddd; width: 35%; vertical-align:middle;">
                        ${left[r]}
                    </td>
                    <td style="padding:5px; border-bottom:1px solid #ddd; width: 5%; text-align:right; vertical-align:middle;">
                        ⚫
                    </td>
                    <td style="padding:5px; border-bottom:1px solid #ddd; width: 20%;"></td> <!-- RUANG KOSONG -->
                    <td style="padding:5px; border-bottom:1px solid #ddd; width: 5%; text-align:left; vertical-align:middle;">
                        ⚫
                    </td>
                    <td style="padding:5px; border-bottom:1px solid #ddd; width: 35%; vertical-align:middle;">
                        ${right[r] || ''}
                    </td>
                </tr>`;
            }

            optionsHtml = `
                <p style="margin-bottom:5px;"><i>Tariklah garis dari titik pernyataan ke titik jawaban yang benar!</i></p>
                <table style="width:100%; border-collapse:collapse; margin-top:5px; margin-bottom:15px; border:1px solid black;">
                    <tr style="background-color:#f2f2f2;">
                        <th colspan="2" style="padding:5px; border:1px solid black; text-align:center;">Pernyataan</th>
                        <th style="padding:5px; border:1px solid black;"></th>
                        <th colspan="2" style="padding:5px; border:1px solid black; text-align:center;">Jawaban</th>
                    </tr>
                    ${rows}
                </table>
            `;
        } else if (item.pilihan && item.pilihan.length > 0) {
            // Format Pilihan Ganda Biasa
            optionsHtml = item.pilihan.map(p => `<p style="margin:2px 0 2px 20px;">${p}</p>`).join('');
        } else {
            // Isian / Uraian
            optionsHtml = '<br/><p>Jawaban: ..........................................................................................</p><br/>';
        }

        return `
            <div style="margin-bottom: 15px;">
                <p><b>${i+1}.</b> ${item.stimulus ? `<div style="border:1px solid #ccc; padding:10px; background:#f9f9f9; margin-bottom:10px; font-style:italic;">${item.stimulus}</div>` : ''} ${item.pertanyaan}</p>
                ${optionsHtml}
            </div>
        `;
    }).join('');

    const content = `
      <html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
      <head><meta charset="utf-8"><title>Soal</title>
      <style>
        body{font-family:'Times New Roman'; font-size:12pt;} 
        table{border-collapse:collapse;width:100%;} 
        th,td{border:1px solid black;padding:5px;}
      </style></head>
      <body>
        <center>
            <h3>${examType.toUpperCase()} - SDN 2 BUNTA</h3>
            <p>Mapel: ${subject} | Kelas: ${grade}</p>
        </center>
        <hr/>
        ${soalContent}
        
        <br clear=all style='page-break-before:always'>
        <h3>Kunci Jawaban</h3>
        ${result.soal.map((item, i) => `<p>${i+1}. ${item.kunci}</p>`).join('')}

        <br clear=all style='page-break-before:always'>
        <h3>KISI-KISI SOAL</h3>
        <table>
          <thead>
            <tr style="background-color: #ccc;">
              <th width="5%">No</th>
              <th width="15%">Standar/CP</th>
              <th width="15%">Tujuan Pembelajaran</th>
              <th width="25%">Indikator Soal</th>
              <th width="10%">Level</th>
              <th width="15%">Bentuk</th>
              <th width="10%">Nomor Soal</th>
            </tr>
          </thead>
          <tbody>
            ${result.kisi_kisi.map(row => `
              <tr>
                <td align="center">${row.no}</td>
                <td>${row.standar}</td>
                <td>${row.tujuan_pembelajaran}</td>
                <td>${row.indikator}</td>
                <td align="center">${row.level_kognitif}</td>
                <td align="center">${row.bentuk_soal}</td>
                <td align="center">${row.nomor_soal}</td>
              </tr>
            `).join('')}
          </tbody>
        </table>
      </body></html>`;
    
    const link = document.createElement('a');
    link.href = URL.createObjectURL(new Blob(['\ufeff', content], {type: 'application/msword'}));
    link.download = `Soal_${subject}_Kelas${grade}_${examType.replace(/\s/g, '_')}.doc`;
    link.click();
  };

  // Helper render berdasarkan bentuk soal
  const renderQuestionOptions = (item) => {
    const b = item.bentuk || questionType;
    
    if (b.includes("Pilihan Ganda Kompleks")) {
      return (
        <div className="grid grid-cols-1 gap-2 pl-4 mt-2">
          {item.pilihan.map((opt, i) => (
            <div key={i} className="flex items-center gap-2">
              <div className="w-4 h-4 border-2 border-gray-400 rounded-sm bg-white"></div>
              <span>{opt}</span>
            </div>
          ))}
        </div>
      );
    } else if (b.includes("Pilihan Ganda") || b === "PG") {
      return (
        <div className="grid grid-cols-1 md:grid-cols-2 gap-2 pl-4 mt-2">
          {item.pilihan.map((opt, i) => (
            <div key={i} className="flex items-center gap-2">
              <div className="w-4 h-4 border-2 border-gray-400 rounded-full bg-white"></div>
              <span>{opt}</span>
            </div>
          ))}
        </div>
      );
    } else if (b.includes("Menjodohkan")) {
      // Memastikan minimal a,b,c,d ditampilkan dengan rapi
      const half = Math.ceil(item.pilihan.length / 2);
      const left = item.pilihan.slice(0, half);
      const right = item.pilihan.slice(half);

      return (
        <div className="mt-3 pl-2">
          <p className="text-sm text-gray-500 italic mb-2">Tarik garis dari titik kiri ke titik kanan untuk menjodohkan.</p>
          
          {/* Layout Tabel Terpisah dengan Ruang Kosong di Tengah */}
          <div className="flex gap-8 items-stretch">
            
            {/* Kolom Kiri (Pernyataan) - TANPA ANGKA */}
            <div className="flex-1 border border-gray-300 rounded bg-white overflow-hidden">
               <div className="bg-gray-100 p-2 border-b border-gray-300 font-bold text-center text-sm">Pernyataan</div>
               {left.map((p, i) => (
                 <div key={i} className="p-3 border-b border-gray-200 last:border-0 flex justify-between items-center h-full min-h-[50px]">
                    <div className="flex gap-2 text-sm">
                       {/* Hapus nomor urut di sini */}
                       <span>{p}</span>
                    </div>
                    <div className="w-3 h-3 bg-black rounded-full ml-2 flex-shrink-0"></div> {/* Dot Kanan */}
                 </div>
               ))}
            </div>

            {/* Kolom Kanan (Jawaban) - TANPA HURUF */}
            <div className="flex-1 border border-gray-300 rounded bg-white overflow-hidden">
               <div className="bg-gray-100 p-2 border-b border-gray-300 font-bold text-center text-sm">Jawaban</div>
               {right.map((p, i) => (
                 <div key={i} className="p-3 border-b border-gray-200 last:border-0 flex items-center h-full min-h-[50px]">
                    <div className="w-3 h-3 bg-black rounded-full mr-3 flex-shrink-0"></div> {/* Dot Kiri */}
                    <div className="flex gap-2 text-sm">
                       {/* Hapus huruf urut di sini */}
                       <span>{p}</span>
                    </div>
                 </div>
               ))}
            </div>

          </div>
        </div>
      );
    } else {
      // Isian / Uraian
      return (
        <div className="mt-4 pl-4">
          <div className="w-full border-b-2 border-dotted border-gray-400 h-8 mb-2"></div>
          <div className="w-full border-b-2 border-dotted border-gray-400 h-8 mb-2"></div>
          {b.includes("Uraian") && <div className="w-full border-b-2 border-dotted border-gray-400 h-8"></div>}
        </div>
      );
    }
  };

  return (
    <div className="min-h-screen bg-gray-50 font-sans text-slate-800 print:bg-white">
      <style>{`@media print {@page {margin: 2cm; size: auto;} body {-webkit-print-color-adjust: exact;}}`}</style>
      
      <header className="bg-blue-700 text-white p-4 shadow-lg print:hidden">
        <div className="max-w-5xl mx-auto flex justify-between items-center">
          <div className="flex items-center gap-3">
            <div className="bg-white text-blue-700 p-2 rounded-lg"><Award size={24} /></div>
            <div><h1 className="text-xl font-bold">APLIKASI PEMBUATAN SOAL</h1><p className="text-xs text-blue-200">SDN 2 Bunta</p></div>
          </div>
          <button onClick={() => setShowSettings(!showSettings)} className="p-2 hover:bg-blue-600 rounded-full"><Settings size={20} /></button>
        </div>
      </header>

      <main className="max-w-5xl mx-auto p-4 print:p-0 print:max-w-none print:mx-0">

        {/* CONFIG CARD */}
        <div className={`bg-white rounded-xl shadow-sm border border-gray-200 p-6 mb-6 print:hidden ${loading ? 'opacity-50 pointer-events-none' : ''}`}>
          {showSettings && (
            <div className="mb-4 bg-blue-50 border border-blue-200 rounded-lg p-3 flex gap-2">
              <input type="password" placeholder="API Key Gemini..." className="flex-1 border rounded px-2 py-1 text-sm" value={apiKey} onChange={(e) => setApiKey(e.target.value)} />
              <button onClick={() => setShowSettings(false)} className="bg-blue-600 text-white px-3 py-1 rounded text-sm">Simpan</button>
              <button onClick={loadDemoData} className="text-xs underline text-gray-500 mt-1">Demo</button>
            </div>
          )}

          <div className="grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
            {/* Baris 1 */}
            <div className="md:col-span-3">
              <label className="text-xs font-bold text-gray-500">Jenis Evaluasi</label>
              <select value={examType} onChange={(e) => setExamType(e.target.value)} className="w-full border p-2 rounded text-sm">
                <option>Latihan Soal</option>
                <option>Ulangan Harian</option>
                <option>Ujian Tengah Semester</option>
                <option>Ujian Akhir Semester</option>
              </select>
            </div>
            <div className="md:col-span-3">
              <label className="text-xs font-bold text-gray-500">Mata Pelajaran</label>
              <select value={subject} onChange={(e) => setSubject(e.target.value)} className="w-full border p-2 rounded text-sm">
                <option>IPAS</option><option>Matematika</option><option>Bahasa Indonesia</option><option>PPKn</option><option>Seni Budaya</option>
              </select>
            </div>
            <div className="md:col-span-2">
              <label className="text-xs font-bold text-gray-500">Kelas</label>
              <select value={grade} onChange={(e) => setGrade(e.target.value)} className="w-full border p-2 rounded text-sm">
                {[1,2,3,4,5,6].map(k=><option key={k} value={k}>Kelas {k}</option>)}
              </select>
            </div>
            <div className="md:col-span-2">
              <label className="text-xs font-bold text-gray-500">Jumlah Soal</label>
              <input type="number" min="1" max="50" value={questionCount} onChange={(e) => setQuestionCount(e.target.value)} className="w-full border p-2 rounded text-sm" />
            </div>
            <div className="md:col-span-2">
              <label className="text-xs font-bold text-gray-500">Kesulitan</label>
              <select value={difficulty} onChange={(e) => setDifficulty(e.target.value)} className="w-full border p-2 rounded text-sm">
                <option>Mudah</option><option>Sedang</option><option>Sulit</option><option>Campuran</option>
              </select>
            </div>
            
            {/* Baris 2 */}
            <div className="md:col-span-3">
              <label className="text-xs font-bold text-gray-500">Bentuk Soal</label>
              <select value={questionType} onChange={(e) => setQuestionType(e.target.value)} className="w-full border p-2 rounded text-sm">
                <option value="Pilihan Ganda">Pilihan Ganda (PG)</option>
                <option value="Pilihan Ganda Kompleks">PG Kompleks</option>
                <option value="Menjodohkan">Menjodohkan</option>
                <option value="Isian Singkat">Isian Singkat</option>
                <option value="Uraian">Uraian / Esai</option>
                <option value="Campuran">Campuran (Semua Jenis)</option>
              </select>
            </div>
            <div className="md:col-span-6">
              <label className="text-xs font-bold text-gray-500">Topik / Materi</label>
              <input type="text" placeholder="Contoh: Rangkaian Listrik, Pecahan, Pantun..." value={topic} onChange={(e) => setTopic(e.target.value)} className="w-full border p-2 rounded text-sm" />
            </div>
            <div className="md:col-span-3">
              <button onClick={handleGenerate} disabled={loading} className="w-full bg-green-600 text-white rounded p-2 text-sm font-bold hover:bg-green-700 flex items-center justify-center gap-2">
                {loading ? <RefreshCw className="animate-spin" size={16} /> : <BookOpen size={16} />} {loading ? '...' : 'Buat Soal'}
              </button>
            </div>
          </div>
          {error && <p className="text-red-500 text-xs mt-2">{error}</p>}
        </div>

        {/* RESULT */}
        {result && (
          <div className="animate-in fade-in slide-in-from-bottom-4">
            <div className="flex justify-between items-center mb-4 print:hidden">
              <div className="flex gap-2">
                <button onClick={() => setActiveTab('soal')} className={`px-3 py-1 rounded text-sm font-bold flex gap-2 ${activeTab==='soal'?'bg-blue-100 text-blue-700':'text-gray-600 hover:bg-white'}`}><FileText size={16}/> Soal</button>
                <button onClick={() => setActiveTab('kisi')} className={`px-3 py-1 rounded text-sm font-bold flex gap-2 ${activeTab==='kisi'?'bg-blue-100 text-blue-700':'text-gray-600 hover:bg-white'}`}><List size={16}/> Kisi-Kisi</button>
              </div>
              <div className="flex gap-2">
                <button onClick={handleDownloadWord} className="bg-indigo-600 text-white px-3 py-1 rounded text-sm flex gap-2 items-center hover:bg-indigo-700"><Download size={16}/> Word</button>
                <button onClick={handlePrint} className="bg-gray-700 text-white px-3 py-1 rounded text-sm flex gap-2 items-center hover:bg-gray-800"><Printer size={16}/> PDF</button>
              </div>
            </div>

            {/* SOAL TAB */}
            <div className={`${activeTab === 'soal' ? 'block' : 'hidden'} bg-white shadow-lg p-8 print:shadow-none print:p-0`}>
              <div className="hidden print:block text-center border-b-2 border-black mb-6 pb-4">
                <h2 className="text-xl font-bold uppercase">Pemerintah Kabupaten Banggai</h2>
                <h3 className="text-2xl font-bold uppercase">SDN 2 BUNTA</h3>
                <p className="text-sm">{examType.toUpperCase()} TAHUN AJARAN 2024/2025</p>
              </div>
              <div className="hidden print:flex justify-between mb-6 text-sm font-medium border-b pb-4">
                <div><p>Mapel: {subject}</p><p>Kelas: {grade}</p></div>
                <div className="text-right"><p>Waktu: 90 Menit</p><p>Nama: ........................</p></div>
              </div>

              <div className="space-y-8 print:space-y-6">
                {result.soal.map((item, index) => (
                  <div key={index} className="break-inside-avoid">
                    <div className="flex gap-2 mb-1 print:hidden">
                      <span className="text-[10px] font-bold px-2 py-0.5 rounded bg-blue-100 text-blue-700 uppercase">{item.kategori}</span>
                      <span className="text-[10px] font-bold px-2 py-0.5 rounded bg-gray-100 text-gray-700 uppercase">{item.bentuk || questionType}</span>
                    </div>
                    <div className="flex gap-3">
                      <span className="font-bold text-lg">{index + 1}.</span>
                      <div className="flex-1">
                        {item.stimulus && (
                          <div className="bg-gray-50 p-3 rounded border border-gray-200 mb-2 italic text-sm text-gray-700 print:bg-white print:border print:border-gray-400 print:p-2 print:text-black">
                            {item.stimulus}
                          </div>
                        )}
                        <p className="font-medium text-base mb-1">{item.pertanyaan}</p>
                        {renderQuestionOptions(item)}
                      </div>
                    </div>
                  </div>
                ))}
              </div>

              {/* KUNCI JAWABAN */}
              <div className="mt-12 pt-4 border-t border-dashed print:break-before-page">
                 <h3 className="font-bold mb-4">Kunci Jawaban (Pegangan Guru)</h3>
                 <div className="grid grid-cols-2 md:grid-cols-3 gap-2 text-sm">
                   {result.soal.map((item, i) => (
                     <div key={i} className="p-1 border rounded bg-gray-50 print:bg-white print:border-black">
                       <span className="font-bold mr-2">{i+1}.</span> {item.kunci}
                     </div>
                   ))}
                 </div>
              </div>
            </div>

            {/* KISI-KISI TAB */}
            <div className={`${activeTab === 'kisi' ? 'block' : 'hidden'} bg-white shadow-lg p-8 print:shadow-none print:p-0`}>
              <div className="hidden print:block text-center mb-6">
                <h3 className="text-xl font-bold">KISI-KISI SOAL</h3>
                <p>SDN 2 Bunta - {subject} Kelas {grade}</p>
              </div>
              <div className="overflow-x-auto">
                <table className="w-full border-collapse border border-gray-300 text-sm">
                  <thead className="bg-gray-100 print:bg-gray-200">
                    <tr>
                      <th className="border p-2 w-10">No</th>
                      <th className="border p-2">Standar/CP</th>
                      <th className="border p-2">Tujuan Pembelajaran</th>
                      <th className="border p-2">Indikator Soal</th>
                      <th className="border p-2 w-16">Level</th>
                      <th className="border p-2 w-24">Bentuk</th>
                      <th className="border p-2 w-16">Nomor Soal</th>
                    </tr>
                  </thead>
                  <tbody>
                    {result.kisi_kisi.map((row, idx) => (
                      <tr key={idx} className="print:break-inside-avoid">
                        <td className="border p-2 text-center">{row.no}</td>
                        <td className="border p-2 text-xs">{row.standar}</td>
                        <td className="border p-2 text-xs">{row.tujuan_pembelajaran}</td>
                        <td className="border p-2">{row.indikator}</td>
                        <td className="border p-2 text-center">{row.level_kognitif}</td>
                        <td className="border p-2 text-center">{row.bentuk_soal}</td>
                        <td className="border p-2 text-center">{row.nomor_soal}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>

          </div>
        )}
      </main>
      
      <footer className="text-center p-4 text-gray-500 text-sm print:hidden">
        &copy; {new Date().getFullYear()} SDN 2 Bunta. DESIGN BY PAK DULL.
      </footer>
    </div>
  );
}
