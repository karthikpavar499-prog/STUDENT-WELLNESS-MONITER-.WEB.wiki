Welcome to the STUDENT-WELLNESS-MONITER-.WEB wiki!
## STUDENT WELLNESS MONITER 
import React, { useState, useEffect } from "react";

// Responsive Wellness App
// Single-file React component (default export). Uses TailwindCSS utility classes and Recharts for charts.
// Features:
// - Daily mood check-ins (1-5, emoji + optional journal)
// - Simple in-browser sentiment analysis of journal text
// - Personalized recommendations based on mood + sentiment
// - Trend visualization (mood over time + sentiment distribution)
// - Persistence using localStorage, import/export JSON
// - Responsive layout, framer-motion micro-interactions (optional)

// Note: This file expects the host app to have Tailwind CSS, recharts, and framer-motion available in the project.

import { LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid, BarChart, Bar, ResponsiveContainer } from "recharts";
import { motion } from "framer-motion";

// --- Simple sentiment analyzer (small lexicon + scoring) ---
const POSITIVE_WORDS = [
  "good", "great", "happy", "joy", "relaxed", "optimistic", "calm", "grateful", "energetic", "peaceful",
];
const NEGATIVE_WORDS = [
  "sad", "angry", "anxious", "stressed", "depressed", "tired", "lonely", "frustrated", "overwhelmed", "scared",
];

function analyzeSentiment(text = "") {
  const words = text.toLowerCase().match(/\b[\w']+\b/g) || [];
  let score = 0;
  words.forEach((w) => {
    if (POSITIVE_WORDS.includes(w)) score += 1;
    if (NEGATIVE_WORDS.includes(w)) score -= 1;
  });
  // Normalize to -1..1
  const max = Math.max(words.length, 1);
  const normalized = Math.max(-1, Math.min(1, score / Math.sqrt(max)));
  let label = "Neutral";
  if (normalized > 0.25) label = "Positive";
  if (normalized < -0.25) label = "Negative";
  return { score: normalized, label };
}

// --- Utility: date key ---
function dateKey(date = new Date()) {
  return date.toISOString().slice(0, 10);
}

// --- Recommendations engine ---
function generateRecommendations(mood, sentimentLabel, journal) {
  const recs = [];
  if (mood <= 2) {
    recs.push("Try a 5–10 minute grounding breathing exercise (box breathing).");
    recs.push("Take a short walk or step outside for fresh air.");
  }
  if (mood >= 4) {
    recs.push("Celebrate this! Consider logging what went well today.");
    recs.push("Share gratitude — message a friend or write 3 things you appreciate.");
  }
  if (sentimentLabel === "Negative") {
    recs.push("Write for 5 minutes: don't edit, just let the feelings flow.");
    recs.push("Try a grounding technique: 5 things you can see, 4 you can touch, 3 you can hear.");
  }
  if (sentimentLabel === "Positive") {
    recs.push("Savour it: journal one memory from today and why it mattered.");
  }

  // Personalized hint if journal mentions 'sleep' or 'work'
  if (/sleep|insomnia|tired/.test(journal.toLowerCase())) {
    recs.push("Consider a wind-down routine: reduce screens 1 hour before bed and try deep breathing.");
  }
  if (/work|deadline|boss|office/.test(journal.toLowerCase())) {
    recs.push("Break tasks into 25-minute focused sprints with short breaks (Pomodoro).");
  }

  // Ensure uniqueness and limit to 6 recommendations
  return Array.from(new Set(recs)).slice(0, 6);
}

export default function WellnessApp() {
  // Data stored by date: { date: { mood: number, journal: string, sentiment: {score,label} } }
  const [dataMap, setDataMap] = useState(() => {
    try {
      const raw = localStorage.getItem("wellness:dataMap");
      return raw ? JSON.parse(raw) : {};
    } catch (e) {
      return {};
    }
  });

  const todayKey = dateKey();
  const todayEntry = dataMap[todayKey] || { mood: null, journal: "", sentiment: { score: 0, label: "Neutral" } };

  const [mood, setMood] = useState(todayEntry.mood);
  const [journal, setJournal] = useState(todayEntry.journal);
  const [sentiment, setSentiment] = useState(todayEntry.sentiment);

  // Persist when dataMap changes
  useEffect(() => {
    localStorage.setItem("wellness:dataMap", JSON.stringify(dataMap));
  }, [dataMap]);

  // Analyze sentiment when journal changes
  useEffect(() => {
    const s = analyzeSentiment(journal);
    setSentiment(s);
  }, [journal]);

  function saveToday() {
    const entry = { mood, journal, sentiment, savedAt: new Date().toISOString() };
    setDataMap((prev) => ({ ...prev, [todayKey]: entry }));
  }

  function deleteEntry(key) {
    const copy = { ...dataMap };
    delete copy[key];
    setDataMap(copy);
  }

  function exportData() {
    const blob = new Blob([JSON.stringify(dataMap, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `wellness-data-${dateKey()}.json`;
    a.click();
    URL.revokeObjectURL(url);
  }

  function importData(file) {
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const parsed = JSON.parse(reader.result);
        setDataMap((prev) => ({ ...prev, ...parsed }));
      } catch (e) {
        alert("Failed to import — invalid JSON");
      }
    };
    reader.readAsText(file);
  }

  // Build arrays for charts (last 30 days)
  const dates = Object.keys(dataMap).sort();
  const recentDates = dates.slice(-30);
  const moodSeries = recentDates.map((d) => ({ date: d, mood: dataMap[d].mood ?? null }));
  const sentimentCounts = { Positive: 0, Neutral: 0, Negative: 0 };
  recentDates.forEach((d) => {
    const lab = dataMap[d].sentiment?.label || "Neutral";
    sentimentCounts[lab] = (sentimentCounts[lab] || 0) + 1;
  });
  const sentimentSeries = Object.entries(sentimentCounts).map(([label, count]) => ({ label, count }));

  const recommendations = generateRecommendations(mood || 3, sentiment.label, journal || "");

  return (
    <div className="min-h-screen bg-gradient-to-br from-white to-gray-50 p-4 md:p-8">
      <div className="max-w-6xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <h1 className="text-2xl md:text-3xl font-semibold">Wellness — daily check-in</h1>
          <div className="text-sm text-gray-600">Progress saved to device • Private</div>
        </header>

        <main className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* Left column: check-in */}
          <section className="lg:col-span-1 bg-white rounded-2xl p-4 shadow-sm">
            <motion.div initial={{ opacity: 0, y: 6 }} animate={{ opacity: 1, y: 0 }}>
              <h2 className="text-lg font-medium mb-3">Today's check-in</h2>

              <div className="mb-4">
                <div className="flex items-center gap-2 mb-2 text-sm text-gray-700">How are you feeling right now?</div>
                <div className="flex gap-2">
                  {[1, 2, 3, 4, 5].map((v) => (
                    <button
                      aria-pressed={mood === v}
                      key={v}
                      onClick={() => setMood(v)}
                      className={`flex-1 p-3 rounded-xl border transition-shadow text-lg ${
                        mood === v ? "shadow-md border-gray-300 bg-gray-100" : "border-transparent"
                      }`}
                    >
                      {v === 1 && "😞 1"}
                      {v === 2 && "😕 2"}
                      {v === 3 && "😐 3"}
                      {v === 4 && "🙂 4"}
                      {v === 5 && "😄 5"}
                    </button>
                  ))}
                </div>
              </div>

              <div className="mb-4">
                <label className="block text-sm mb-1">Journal (optional)</label>
                <textarea
                  value={journal}
                  onChange={(e) => setJournal(e.target.value)}
                  rows={5}
                  className="w-full rounded-lg border p-2 text-sm"
                  placeholder="Write freely — I am listening."
                />
                <div className="text-xs text-gray-500 mt-1">Sentiment: {sentiment.label} (score {sentiment.score.toFixed(2)})</div>
              </div>

              <div className="flex gap-2">
                <button onClick={saveToday} className="flex-1 py-2 rounded-lg bg-indigo-600 text-white font-medium">
                  Save check-in
                </button>
                <button
                  onClick={() => {
                    setMood(null);
                    setJournal("");
                    setSentiment({ score: 0, label: "Neutral" });
                  }}
                  className="py-2 px-4 rounded-lg border"
                >
                  Clear
                </button>
              </div>
            </motion.div>
          </section>

          {/* Center: charts */}
          <section className="lg:col-span-2 bg-white rounded-2xl p-4 shadow-sm">
            <h2 className="text-lg font-medium mb-3">Trends</h2>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div className="h-56">
                <div className="text-sm text-gray-700 mb-2">Mood (last {recentDates.length} days)</div>
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={moodSeries}>
                    <CartesianGrid strokeDasharray="3 3" />
                    <XAxis dataKey="date" tickFormatter={(d) => d.slice(5)} />
                    <YAxis domain={[1, 5]} allowDecimals={false} />
                    <Tooltip />
                    <Line type="monotone" dataKey="mood" stroke="#8884d8" strokeWidth={3} dot={{ r: 2 }} />
                  </LineChart>
                </ResponsiveContainer>
              </div>

              <div className="h-56">
                <div className="text-sm text-gray-700 mb-2">Sentiment distribution</div>
                <ResponsiveContainer width="100%" height="100%">
                  <BarChart data={sentimentSeries} layout="vertical">
                    <XAxis type="number" />
                    <YAxis dataKey="label" type="category" />
                    <Tooltip />
                    <Bar dataKey="count" barSize={20} />
                  </BarChart>
                </ResponsiveContainer>
              </div>
            </div>

            <div className="mt-4">
              <h3 className="font-medium mb-2">Recent entries</h3>
              <div className="space-y-2 max-h-48 overflow-auto">
                {recentDates.length === 0 && <div className="text-sm text-gray-500">No entries yet — start with today's check-in.</div>}
                {recentDates.slice().reverse().map((d) => (
                  <div key={d} className="p-3 rounded-lg border">
                    <div className="flex items-center justify-between text-sm text-gray-700 mb-1">
                      <div>{d}</div>
                      <div className="flex items-center gap-2">
                        <div>Mood: {dataMap[d].mood ?? "—"}</div>
                        <div>• Sentiment: {dataMap[d].sentiment?.label || "Neutral"}</div>
                        <button onClick={() => deleteEntry(d)} className="text-xs text-red-500 ml-2">Delete</button>
                      </div>
                    </div>
                    <div className="text-sm text-gray-600">{dataMap[d].journal ? dataMap[d].journal : <em className="text-gray-400">No journal</em>}</div>
                  </div>
                ))}
              </div>
            </div>
          </section>

          {/* Right column: recommendations + settings */}
          <section className="lg:col-span-3 bg-white rounded-2xl p-4 shadow-sm">
            <div className="md:flex md:items-start md:gap-6">
              <div className="flex-1">
                <h2 className="text-lg font-medium mb-2">Personalized recommendations</h2>
                <div className="grid md:grid-cols-3 gap-2">
                  {recommendations.length === 0 && <div className="text-sm text-gray-500">No suggestions — try saving a check-in to get personalized ideas.</div>}
                  {recommendations.map((r, i) => (
                    <motion.div key={i} className="p-3 rounded-lg border" whileHover={{ scale: 1.02 }}>
                      <div className="text-sm">{r}</div>
                    </motion.div>
                  ))}
                </div>
              </div>

              <aside className="w-full md:w-64 mt-4 md:mt-0">
                <h3 className="text-sm font-medium mb-2">Data & settings</h3>
                <div className="space-y-2 text-sm">
                  <div className="flex gap-2">
                    <button onClick={exportData} className="flex-1 py-2 rounded-lg border">Export JSON</button>
                    <label className="flex-1 py-2 rounded-lg border text-center cursor-pointer">
                      Import
                      <input
                        type="file"
                        accept="application/json"
                        className="hidden"
                        onChange={(e) => {
                          const f = e.target.files?.[0];
                          if (f) importData(f);
                        }}
                      />
                    </label>
                  </div>
                  <div>
                    <button
                      onClick={() => {
                        if (confirm("Delete all saved entries? This cannot be undone.")) {
                          setDataMap({});
                        }
                      }}
                      className="w-full py-2 rounded-lg border text-red-600"
                    >
                      Clear all data
                    </button>
                  </div>
                  <div className="pt-2 text-xs text-gray-500">Local-first: your data stays in this browser unless you export it.</div>
                </div>
              </aside>
            </div>
          </section>
        </main>

        <footer className="mt-6 text-center text-xs text-gray-500">Built with privacy-first principles • For prototyping use only</footer>
      </div>
    </div>
  );
}
