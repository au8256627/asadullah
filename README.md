<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>বাচ্চাদের পার্টি ড্রেস</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts for Bengali -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Hind Siliguri', sans-serif;
    }
    /* Add a subtle animation for modal */
    #ai-modal > div {
        transition: transform 0.3s ease-out, opacity 0.3s ease-out;
    }
    #ai-modal.hidden > div {
        transform: scale(0.95);
        opacity: 0;
    }
  </style>
</head>
<body class="bg-pink-50 text-gray-800">

  <!-- Header -->
  <header class="bg-white shadow-md sticky top-0 z-50">
      <nav class="container mx-auto px-6 py-3 flex justify-between items-center">
          <div class="text-2xl font-bold text-pink-600">
             কিডস ফ্যাশন
          </div>
          <div class="hidden md:flex space-x-6 items-center">
              <a href="#" class="text-gray-600 hover:text-pink-500">হোম</a>
              <a href="#products" class="text-gray-600 hover:text-pink-500">কালেকশন</a>
              <a href="#ai-suggester" class="text-gray-600 hover:text-pink-500">AI পরামর্শ</a>
              <a href="#offer" class="text-gray-600 hover:text-pink-500">অফার</a>
              <a href="#faq" class="text-gray-600 hover:text-pink-500">প্রশ্নাবলী</a>
          </div>
          <button class="bg-pink-600 text-white px-4 py-2 rounded-full shadow-lg hover:bg-pink-700 transition-all duration-300">
            যোগাযোগ
          </button>
      </nav>
  </header>

  <!-- Hero Section -->
  <section class="bg-gradient-to-r from-pink-200 via-purple-100 to-yellow-100 text-center py-20 px-4">
    <h1 class="text-4xl md:text-6xl font-bold mb-4 text-gray-800 leading-tight">
      আপনার ছোট্ট রাজকুমারী ও রাজপুত্রের জন্য পারফেক্ট পার্টি ড্রেস!
    </h1>
    <p class="text-lg md:text-xl text-gray-600 mb-8 max-w-2xl mx-auto">আমাদের কালেকশনের প্রতিটি পোশাক আরামদায়ক, স্টাইলিশ এবং যেকোনো উৎসবের জন্য একদম উপযুক্ত।</p>
    <button class="bg-pink-600 text-white px-8 py-3 rounded-full shadow-xl hover:bg-pink-700 transition-transform duration-300 hover:scale-105 transform">
       এখনই কিনুন
    </button>
  </section>

  <!-- Featured Products -->
  <section id="products" class="py-16 px-6 bg-white">
    <div class="text-center mb-12">
        <h2 class="inline-block text-3xl font-bold pb-2 border-b-4 border-pink-300">✨ আমাদের সেরা কালেকশন ✨</h2>
    </div>
    <div class="container mx-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
      <!-- Product Card 1 -->
      <div class="bg-white rounded-xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2 group">
        <div class="overflow-hidden">
            <img src="https://placehold.co/600x400/FFC0CB/333333?text=চমৎকার+পার্টি+ফ্রক" alt="পার্টি ফ্রক" class="w-full h-64 object-cover group-hover:scale-110 transition-transform duration-500">
        </div>
        <div class="p-6 text-center">
          <h3 class="text-xl font-bold mb-2">পার্টি ফ্রক</h3>
          <p class="text-sm text-gray-600 mb-4 h-12">সুন্দর ও আরামদায়ক ডিজাইন, যা আপনার সোনামণিকে দেবে রাজকুমারীর অনুভূতি।</p>
           <button class="w-full bg-pink-100 text-pink-700 font-semibold px-4 py-2 rounded-lg hover:bg-pink-600 hover:text-white transition-colors duration-300">
              বিস্তারিত দেখুন
            </button>
            <button onclick="showAiDescription('পার্টি ফ্রক')" class="mt-2 w-full bg-purple-100 text-purple-700 font-semibold px-4 py-2 rounded-lg hover:bg-purple-600 hover:text-white transition-colors duration-300">
               ✨ AI দিয়ে বিবরণ দেখুন
            </button>
        </div>
      </div>
      <!-- Product Card 2 -->
      <div class="bg-white rounded-xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2 group">
        <div class="overflow-hidden">
            <img src="https://placehold.co/600x400/A0D2EB/333333?text=স্টাইলিশ+বেবি+স্যুট" alt="বেবি স্যুট" class="w-full h-64 object-cover group-hover:scale-110 transition-transform duration-500">
        </div>
        <div class="p-6 text-center">
          <h3 class="text-xl font-bold mb-2">বেবি স্যুট</h3>
          <p class="text-sm text-gray-600 mb-4 h-12">আপনার রাজপুত্রের ফ্যাশনেবল লুকের জন্য মানানসই ও আরামদায়ক স্যুট।</p>
           <button class="w-full bg-pink-100 text-pink-700 font-semibold px-4 py-2 rounded-lg hover:bg-pink-600 hover:text-white transition-colors duration-300">
              বিস্তারিত দেখুন
            </button>
            <button onclick="showAiDescription('বেবি স্যুট')" class="mt-2 w-full bg-purple-100 text-purple-700 font-semibold px-4 py-2 rounded-lg hover:bg-purple-600 hover:text-white transition-colors duration-300">
               ✨ AI দিয়ে বিবরণ দেখুন
            </button>
        </div>
      </div>
      <!-- Product Card 3 -->
      <div class="bg-white rounded-xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2 group">
         <div class="overflow-hidden">
            <img src="https://placehold.co/600x400/F8D7DA/333333?text=স্বপ্নের+প্রিন্সেস+ড্রেস" alt="প্রিন্সেস ড্রেস" class="w-full h-64 object-cover group-hover:scale-110 transition-transform duration-500">
        </div>
        <div class="p-6 text-center">
          <h3 class="text-xl font-bold mb-2">প্রিন্সেস ড্রেস</h3>
          <p class="text-sm text-gray-600 mb-4 h-12">যেকোনো জন্মদিন বা বিশেষ অনুষ্ঠানের জন্য একদম পারফেক্ট ও আকর্ষণীয়।</p>
           <button class="w-full bg-pink-100 text-pink-700 font-semibold px-4 py-2 rounded-lg hover:bg-pink-600 hover:text-white transition-colors duration-300">
              বিস্তারিত দেখুন
            </button>
            <button onclick="showAiDescription('প্রিন্সেস ড্রেস')" class="mt-2 w-full bg-purple-100 text-purple-700 font-semibold px-4 py-2 rounded-lg hover:bg-purple-600 hover:text-white transition-colors duration-300">
               ✨ AI দিয়ে বিবরণ দেখুন
            </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Features -->
  <section class="bg-yellow-50 py-16 px-6">
    <h2 class="text-3xl font-bold text-center mb-10">🌟 কেন আমাদের বেছে নেবেন?</h2>
    <div class="container mx-auto grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
        <div class="bg-white/70 p-6 rounded-xl shadow-md transform transition-transform duration-300 hover:scale-105">
            <span class="text-5xl mb-3 block">🌸</span>
            <p class="font-semibold">কোমল ও আরামদায়ক ফেব্রিক</p>
        </div>
        <div class="bg-white/70 p-6 rounded-xl shadow-md transform transition-transform duration-300 hover:scale-105">
            <span class="text-5xl mb-3 block">👗</span>
            <p class="font-semibold">আধুনিক ও ট্রেন্ডি ডিজাইন</p>
        </div>
        <div class="bg-white/70 p-6 rounded-xl shadow-md transform transition-transform duration-300 hover:scale-105">
            <span class="text-5xl mb-3 block">🎂</span>
            <p class="font-semibold">যেকোনো অনুষ্ঠানের জন্য উপযুক্ত</p>
        </div>
        <div class="bg-white/70 p-6 rounded-xl shadow-md transform transition-transform duration-300 hover:scale-105">
            <span class="text-5xl mb-3 block">🚚</span>
            <p class="font-semibold">সারা দেশে দ্রুত ডেলিভারি</p>
        </div>
    </div>
  </section>

  <!-- AI Dress Suggester -->
  <section id="ai-suggester" class="py-16 px-6 bg-pink-100/50">
      <div class="container mx-auto text-center">
          <h2 class="text-3xl font-bold mb-4">✨ আপনার সোনামণির জন্য সেরা পোশাকটি খুঁজুন</h2>
          <p class="text-gray-600 mb-8 max-w-2xl mx-auto">অনুষ্ঠানের ধরন, আপনার বাচ্চার বয়স ও পছন্দের রঙ জানান, আর আমাদের AI ফ্যাশন অ্যাডভাইজর আপনাকে সেরা পোশাকটি খুঁজে দেবে!</p>

          <div class="max-w-xl mx-auto bg-white p-8 rounded-2xl shadow-lg">
              <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                  <div>
                      <label for="occasion" class="block text-left font-semibold mb-1 text-gray-700">অনুষ্ঠান</label>
                      <select id="occasion" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-pink-500 focus:border-pink-500">
                          <option>জন্মদিন</option>
                          <option>বিয়ে</option>
                          <option>ঈদ উৎসব</option>
                          <option>পূজা</option>
                      </select>
                  </div>
                  <div>
                      <label for="age" class="block text-left font-semibold mb-1 text-gray-700">বয়স (বছর)</label>
                      <input type="number" id="age" placeholder="e.g., 5" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-pink-500 focus:border-pink-500">
                  </div>
                  <div>
                      <label for="color" class="block text-left font-semibold mb-1 text-gray-700">প্রিয় রঙ</label>
                      <input type="text" id="color" placeholder="e.g., গোলাপী" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-pink-500 focus:border-pink-500">
                  </div>
              </div>
              <button id="getSuggestionBtn" class="bg-gradient-to-r from-pink-500 to-red-400 text-white font-bold px-8 py-3 rounded-full shadow-lg hover:shadow-xl transition-all duration-300 transform hover:scale-105">
                  পরামর্শ নিন
              </button>
          </div>

          <div id="suggestionResult" class="mt-8 text-left max-w-xl mx-auto bg-white p-6 rounded-2xl shadow-inner min-h-[100px] hidden">
              <div id="loader" class="flex justify-center items-center hidden">
                  <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-pink-500"></div>
                  <p class="ml-3 text-gray-600">আপনার জন্য সেরা পরামর্শ তৈরি করা হচ্ছে...</p>
              </div>
              <p id="suggestionText" class="text-gray-700 leading-relaxed"></p>
          </div>
      </div>
  </section>


  <!-- Testimonials -->
  <section class="py-16 px-6">
    <h2 class="text-3xl font-bold text-center mb-10">💬 আমাদের গ্রাহকরা যা বলেন</h2>
    <div class="container mx-auto grid grid-cols-1 md:grid-cols-2 gap-8">
      <div class="bg-white p-6 rounded-xl shadow-lg relative">
        <div class="absolute top-0 left-6 -translate-y-1/2 bg-pink-600 text-white rounded-full p-3 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" /></svg>
        </div>
        <p class="mt-4 italic">"আমার মেয়েটি ড্রেসটি পরে অনেক খুশি হয়েছে। কাপড়ের মান খুবই ভালো আর ডিজাইনটাও সুন্দর। ফটোশুটও দুর্দান্ত হয়েছে!"</p>
        <span class="block mt-4 font-semibold text-right text-pink-600">— সুমি আক্তার</span>
      </div>
      <div class="bg-white p-6 rounded-xl shadow-lg relative">
        <div class="absolute top-0 left-6 -translate-y-1/2 bg-pink-600 text-white rounded-full p-3 shadow-lg">
           <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" /></svg>
        </div>
        <p class="mt-4 italic">"ডেলিভারি সময়মতো পেয়েছি এবং প্রোডাক্টের কোয়ালিটি সত্যিই অসাধারণ। আপনাদের সেবা প্রশংসার যোগ্য। ধন্যবাদ!"</p>
        <span class="block mt-4 font-semibold text-right text-pink-600">— রফিক হাসান</span>
      </div>
    </div>
  </section>

  <!-- Offer -->
  <section id="offer" class="bg-gradient-to-r from-pink-500 to-red-400 text-white py-16 text-center px-4">
    <h2 class="text-4xl font-bold mb-3 animate-pulse">🎁 বছরের সেরা অফার চলছে!</h2>
    <p class="text-xl mb-6">আজই আপনার পছন্দের পোশাক অর্ডার করুন আর উপভোগ করুন – ফ্রি শিপিং + Buy 2 Get 1 Free</p>
    <button class="bg-white text-pink-700 px-8 py-3 rounded-full font-bold shadow-xl transform transition-transform duration-300 hover:scale-105">
      অফারটি লুফে নিন
    </button>
  </section>

  <!-- FAQ -->
  <section id="faq" class="py-16 px-6">
    <h2 class="text-3xl font-bold text-center mb-10">❓ সাধারণ প্রশ্নাবলী</h2>
    <div class="max-w-3xl mx-auto space-y-4">
      <details class="bg-white p-4 rounded-lg shadow-md group">
        <summary class="font-semibold cursor-pointer flex justify-between items-center">
          সাইজ কীভাবে বাছাই করবো?
          <span class="transform transition-transform duration-300 group-open:rotate-180 text-pink-500">▼</span>
        </summary>
        <p class="mt-3 text-gray-600">আমাদের প্রতিটি পণ্যের বিবরণে একটি সাইজ চার্ট দেওয়া আছে। আপনি আপনার বাচ্চার বয়স এবং উচ্চতা অনুযায়ী সঠিক সাইজটি বেছে নিতে পারেন। কোনো প্রয়োজনে আমাদের কাস্টমার কেয়ারে যোগাযোগ করতে পারেন।</p>
      </details>
      <details class="bg-white p-4 rounded-lg shadow-md group">
        <summary class="font-semibold cursor-pointer flex justify-between items-center">
          ডেলিভারি কত দিনের মধ্যে পাবো?
           <span class="transform transition-transform duration-300 group-open:rotate-180 text-pink-500">▼</span>
        </summary>
        <p class="mt-3 text-gray-600">ঢাকার ভেতরে ২-৩ কার্যদিবসের মধ্যে এবং ঢাকার বাইরে ৪-৫ কার্যদিবসের মধ্যে ডেলিভারি সম্পন্ন করা হয়।</p>
      </details>
      <details class="bg-white p-4 rounded-lg shadow-md group">
        <summary class="font-semibold cursor-pointer flex justify-between items-center">
          রিটার্ন বা এক্সচেঞ্জ করার সুযোগ আছে কি?
           <span class="transform transition-transform duration-300 group-open:rotate-180 text-pink-500">▼</span>
        </summary>
        <p class="mt-3 text-gray-600">হ্যাঁ, ডেলিভারি পাওয়ার ৭ দিনের মধ্যে আপনি কোনো সমস্যা থাকলে পণ্য রিটার্ন বা এক্সচেঞ্জ করতে পারবেন। এক্ষেত্রে পণ্যটি অবশ্যই অব্যবহৃত থাকতে হবে।</p>
      </details>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-white py-8 text-center">
    <div class="container mx-auto">
        <p class="font-semibold text-lg mb-4">যেকোনো প্রয়োজনে আমাদের সাথে যোগাযোগ করুন</p>
        <p class="mb-2">📞 <a href="tel:01806007585" class="hover:text-pink-400">01806007585</a> | ✉️ <a href="mailto:support@kidsdress.com" class="hover:text-pink-400">support@kidsdress.com</a></p>
        <div class="flex justify-center space-x-4 mt-4 text-2xl">
            <a href="#" class="hover:text-pink-400 transition-colors">Facebook</a>
            <a href="#" class="hover:text-pink-400 transition-colors">Instagram</a>
            <a href="#" class="hover:text-pink-400 transition-colors">YouTube</a>
        </div>
        <p class="mt-6 text-sm text-gray-400">&copy; ২০২৩ কিডস ফ্যাশন। সর্বস্বত্ব সংরক্ষিত।</p>
    </div>
  </footer>

  <!-- AI Description Modal -->
  <div id="ai-modal" class="fixed inset-0 bg-black bg-opacity-60 flex justify-center items-center z-[100] hidden transition-opacity duration-300">
      <div class="bg-white rounded-2xl shadow-2xl p-6 md:p-8 max-w-lg w-[90%] m-4 transform scale-100 opacity-100">
          <div class="flex justify-between items-center mb-4">
              <h3 id="modal-title" class="text-2xl font-bold text-pink-600"></h3>
              <button id="close-modal-btn" class="text-gray-500 hover:text-gray-800 text-3xl font-bold">&times;</button>
          </div>
          <div id="modal-loader" class="flex justify-center items-center py-8 hidden">
               <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-pink-500"></div>
               <p class="ml-3 text-gray-600">আপনার জন্য বিবরণ তৈরি হচ্ছে...</p>
          </div>
          <p id="modal-content" class="text-gray-700 leading-relaxed"></p>
      </div>
  </div>


<script>
    // --- DOM Elements ---
    const getSuggestionBtn = document.getElementById('getSuggestionBtn');
    const suggestionResult = document.getElementById('suggestionResult');
    const suggestionLoader = document.getElementById('loader');
    const suggestionText = document.getElementById('suggestionText');
    
    const aiModal = document.getElementById('ai-modal');
    const modalTitle = document.getElementById('modal-title');
    const modalLoader = document.getElementById('modal-loader');
    const modalContent = document.getElementById('modal-content');
    const closeModalBtn = document.getElementById('close-modal-btn');

    // --- Gemini API Configuration ---
    const API_KEY = ""; // This will be handled by the environment.
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${API_KEY}`;
    
    /**
     * Calls the Gemini API with a given prompt and handles retries.
     * @param {string} prompt The prompt to send to the API.
     * @returns {Promise<string|null>} The generated text or null on failure.
     */
    async function callGemini(prompt, maxRetries = 3) {
        let attempt = 0;
        while (attempt < maxRetries) {
            try {
                const payload = {
                    contents: [{ parts: [{ text: prompt }] }],
                };
                const response = await fetch(API_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    throw new Error(`API Error: ${response.statusText}`);
                }

                const result = await response.json();
                const candidate = result.candidates?.[0];

                if (candidate && candidate.content?.parts?.[0]?.text) {
                    return candidate.content.parts[0].text;
                } else {
                    console.error("Unexpected API response structure:", result);
                    return "দুঃখিত, একটি অপ্রত্যাশিত সমস্যা হয়েছে।";
                }
            } catch (error) {
                console.error(`Attempt ${attempt + 1} failed:`, error);
                attempt++;
                if (attempt < maxRetries) {
                    const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
                    await new Promise(res => setTimeout(res, delay));
                } else {
                    return "দুঃখিত, এই মুহূর্তে উত্তর তৈরি করা যাচ্ছে না। অনুগ্রহ করে কিছুক্ষণ পর আবার চেষ্টা করুন।";
                }
            }
        }
        return null;
    }

    // --- Event Listener for Dress Suggester ---
    if (getSuggestionBtn) {
        getSuggestionBtn.addEventListener('click', async () => {
            const occasion = document.getElementById('occasion').value;
            const age = document.getElementById('age').value;
            const color = document.getElementById('color').value;

            if (!age) {
                alert("অনুগ্রহ করে আপনার বাচ্চার বয়স লিখুন।");
                return;
            }

            suggestionResult.classList.remove('hidden');
            suggestionLoader.classList.remove('hidden');
            suggestionText.textContent = '';
            
            const prompt = `You are a friendly and cheerful kids' fashion advisor for a Bangladeshi e-commerce site named 'কিডস ফ্যাশন'. Your response must be in Bengali.
            A customer is looking for a dress for their ${age}-year-old child.
            The occasion is: ${occasion}.
            Their favorite color is: ${color}.
            Based on this, suggest one of our dress types (পার্টি ফ্রক, বেবি স্যুট, or প্রিন্সেস ড্রেস) and write a short, magical, and convincing paragraph (2-3 sentences) explaining why it's the perfect choice. Keep the tone joyful and celebratory. Don't use markdown or special formatting.`;
            
            const resultText = await callGemini(prompt);
            
            suggestionLoader.classList.add('hidden');
            suggestionText.textContent = resultText || "একটি সমস্যা হয়েছে।";
        });
    }

    // --- Functions for AI Description Modal ---
    async function showAiDescription(productName) {
        aiModal.classList.remove('hidden');
        modalLoader.classList.remove('hidden');
        modalTitle.textContent = productName;
        modalContent.textContent = '';

        const prompt = `You are a creative copywriter for 'কিডস ফ্যাশন', a kids' clothing brand in Bangladesh. Your response must be in Bengali.
        Write a short, magical, and appealing product description (about 2-4 sentences) for a "${productName}".
        Focus on how special the child will feel wearing it. For example, for a Princess Dress, talk about fairy tales. For a Baby Suit, talk about looking smart and charming. For a Party Frock, talk about fun and celebration. Don't use markdown.`;

        const resultText = await callGemini(prompt);
        
        modalLoader.classList.add('hidden');
        modalContent.textContent = resultText || "একটি সমস্যা হয়েছে।";
    }

    function hideAiDescription() {
        aiModal.classList.add('hidden');
    }

    // --- Event Listeners for Modal ---
    if(closeModalBtn && aiModal) {
        closeModalBtn.addEventListener('click', hideAiDescription);
        aiModal.addEventListener('click', (event) => {
            // Close modal only if the click is on the background overlay
            if (event.target === aiModal) {
                hideAiDescription();
            }
        });
    }
    
    // Make the showAiDescription function globally accessible
    window.showAiDescription = showAiDescription;
</script>

</body>
</html>


