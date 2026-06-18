<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FlowState SOP Dashboard</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
    .font-heading { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body>
  <div id="root">
    <div class="min-h-screen bg-gray-50 text-gray-900">
      
      <!-- Sidebar -->
      <aside class="fixed left-0 top-0 h-full bg-slate-900 text-white z-40 flex flex-col transition-all duration-300 w-64">
        <div class="p-5 border-b border-white/10">
          <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-lg bg-blue-600 flex items-center justify-center flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-white"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
            </div>
            <div>
              <h1 class="font-heading text-lg font-bold tracking-tight">SOP Hub</h1>
              <p class="text-xs text-white/50">Management System</p>
            </div>
          </div>
        </div>
        
        <nav class="flex-1 py-4 px-3 space-y-1">
          <a class="flex items-center gap-3 px-3 py-2.5 rounded-lg transition-all duration-200 text-sm font-medium bg-blue-600 text-white" href="#">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><rect width="7" height="9" x="3" y="3" rx="1"></rect><rect width="7" height="5" x="14" y="3" rx="1"></rect><rect width="7" height="9" x="14" y="12" rx="1"></rect><rect width="7" height="5" x="3" y="16" rx="1"></rect></svg>
            <span>Dashboard</span>
          </a>
          <a class="flex items-center gap-3 px-3 py-2.5 rounded-lg transition-all duration-200 text-sm font-medium text-white/70 hover:bg-white/10 hover:text-white" href="#">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
            <span>All SOPs</span>
          </a>
          <a class="flex items-center gap-3 px-3 py-2.5 rounded-lg transition-all duration-200 text-sm font-medium text-white/70 hover:bg-white/10 hover:text-white" href="#">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" x2="12" y1="3" y2="15"></line></svg>
            <span>Upload SOP</span>
          </a>
          <a class="flex items-center gap-3 px-3 py-2.5 rounded-lg transition-all duration-200 text-sm font-medium text-white/70 hover:bg-white/10 hover:text-white" href="#">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><path d="M21.801 10A10 10 0 1 1 17 3.335"></path><path d="m9 11 3 3L22 4"></path></svg>
            <span>Approvals</span>
          </a>
          <a class="flex items-center gap-3 px-3 py-2.5 rounded-lg transition-all duration-200 text-sm font-medium text-white/70 hover:bg-white/10 hover:text-white" href="#">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><rect width="20" height="5" x="2" y="3" rx="1"></rect><path d="M4 8v11a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8"></path><path d="M10 12h4"></path></svg>
            <span>Archive</span>
          </a>
        </nav>
        
        <div class="p-3 border-t border-white/10">
          <button class="flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium text-white/50 hover:text-white hover:bg-white/10 transition-all w-full">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 flex-shrink-0"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path><polyline points="16 17 21 12 16 7"></polyline><line x1="21" x2="9" y1="12" y2="12"></line></svg>
            <span>Logout</span>
          </button>
        </div>
      </aside>

      <!-- Main Content -->
      <div class="transition-all duration-300 ml-64">
        
        <!-- Header -->
        <header class="sticky top-0 z-30 bg-white/80 backdrop-blur-md border-b border-gray-200 h-16 flex items-center justify-between px-6">
          <button class="p-2 rounded-lg hover:bg-gray-100 transition-colors">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-gray-500"><line x1="4" x2="20" y1="12" y2="12"></line><line x1="4" x2="20" y1="6" y2="6"></line><line x1="4" x2="20" y1="18" y2="18"></line></svg>
          </button>
          <div class="flex items-center gap-3">
            <div class="text-right">
              <p class="text-sm font-medium text-gray-900">Sabastian Luke</p>
              <p class="text-xs text-gray-500">logistics@magua-gy.com</p>
            </div>
            <div class="w-9 h-9 rounded-full bg-blue-600 flex items-center justify-center text-white font-heading font-bold text-sm">S</div>
          </div>
        </header>

        <main class="p-6 max-w-7xl mx-auto">
          <div class="space-y-8">
            
            <!-- Page Title -->
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div>
                <h1 class="font-heading text-2xl font-bold text-gray-900">Dashboard</h1>
                <p class="text-gray-500 text-sm mt-1">Overview of your SOP management system</p>
              </div>
              <button id="uploadBtn" class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors shadow h-9 px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white gap-2">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" x2="12" y1="3" y2="15"></line></svg>
                Upload SOP
              </button>
            </div>

            <!-- Stats Grid -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <div class="bg-white rounded-xl border border-gray-200 p-5 shadow-sm">
                <div class="flex items-center justify-between mb-3">
                  <div class="w-10 h-10 rounded-lg flex items-center justify-center bg-blue-50 text-blue-600">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
                  </div>
                </div>
                <p class="text-2xl font-heading font-bold text-gray-900">8</p>
                <p class="text-sm text-gray-500 mt-0.5">Total SOPs</p>
              </div>
              <div class="bg-white rounded-xl border border-gray-200 p-5 shadow-sm">
                <div class="flex items-center justify-between mb-3">
                  <div class="w-10 h-10 rounded-lg flex items-center justify-center bg-amber-50 text-amber-600">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
                  </div>
                </div>
                <p class="text-2xl font-heading font-bold text-gray-900">2</p>
                <p class="text-sm text-gray-500 mt-0.5">Pending Approval</p>
              </div>
              <div class="bg-white rounded-xl border border-gray-200 p-5 shadow-sm">
                <div class="flex items-center justify-between mb-3">
                  <div class="w-10 h-10 rounded-lg flex items-center justify-center bg-emerald-50 text-emerald-600">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><path d="M21.801 10A10 10 0 1 1 17 3.335"></path><path d="m9 11 3 3L22 4"></path></svg>
                  </div>
                </div>
                <p class="text-2xl font-heading font-bold text-gray-900">3</p>
                <p class="text-sm text-gray-500 mt-0.5">Approved</p>
              </div>
              <div class="bg-white rounded-xl border border-gray-200 p-5 shadow-sm">
                <div class="flex items-center justify-between mb-3">
                  <div class="w-10 h-10 rounded-lg flex items-center justify-center bg-red-50 text-red-600">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><circle cx="12" cy="12" r="10"></circle><path d="m15 9-6 6"></path><path d="m9 9 6 6"></path></svg>
                  </div>
                </div>
                <p class="text-2xl font-heading font-bold text-gray-900">1</p>
                <p class="text-sm text-gray-500 mt-0.5">Rejected</p>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
              <!-- Recent SOPs -->
              <div class="lg:col-span-2">
                <div class="flex items-center justify-between mb-4">
                  <h2 class="font-heading font-semibold text-gray-900 text-lg">Recent SOPs</h2>
                  <a class="text-sm text-blue-600 hover:underline flex items-center gap-1" href="#">View all <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg></a>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  
                  <!-- SOP Card 1 -->
                  <a class="group block bg-white rounded-xl border border-gray-200 p-5 shadow-sm hover:shadow-lg hover:border-blue-600/30 transition-all duration-300" href="#">
                    <div class="flex items-start justify-between mb-3">
                      <div class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-gray-500"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
                      </div>
                      <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700"><span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>Approved</span>
                    </div>
                    <h3 class="font-heading font-semibold text-gray-900 mb-1 line-clamp-1 group-hover:text-blue-600 transition-colors">Emergency Evacuation Procedure</h3>
                    <p class="text-sm text-gray-500 line-clamp-2 mb-4 min-h-[2.5rem]">Step-by-step guide for safe building evacuation during emergencies including fire, earthquake, and severe weather events.</p>
                    <div class="flex items-center gap-4 text-xs text-gray-500">
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M8 2v4"></path><path d="M16 2v4"></path><rect width="18" height="18" x="3" y="4" rx="2"></rect><path d="M3 10h18"></path></svg>Jun 17, 2026</span>
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>Sarah Johnson</span>
                    </div>
                    <div class="flex items-center justify-between mt-4 pt-3 border-t border-gray-200">
                      <div class="flex items-center gap-2"><span class="text-xs text-gray-500 bg-gray-100 px-2 py-0.5 rounded">Safety</span><span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-red-50 text-red-600">Critical</span></div>
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500 group-hover:text-blue-600 group-hover:translate-x-1 transition-all"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg>
                    </div>
                  </a>

                  <!-- SOP Card 2 -->
                  <a class="group block bg-white rounded-xl border border-gray-200 p-5 shadow-sm hover:shadow-lg hover:border-blue-600/30 transition-all duration-300" href="#">
                    <div class="flex items-start justify-between mb-3">
                      <div class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-gray-500"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
                      </div>
                      <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700"><span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>Approved</span>
                    </div>
                    <h3 class="font-heading font-semibold text-gray-900 mb-1 line-clamp-1 group-hover:text-blue-600 transition-colors">New Employee Onboarding Process</h3>
                    <p class="text-sm text-gray-500 line-clamp-2 mb-4 min-h-[2.5rem]">Comprehensive onboarding procedure for new hires including documentation, system access, training schedule, and first-week checklist.</p>
                    <div class="flex items-center gap-4 text-xs text-gray-500">
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M8 2v4"></path><path d="M16 2v4"></path><rect width="18" height="18" x="3" y="4" rx="2"></rect><path d="M3 10h18"></path></svg>Jun 17, 2026</span>
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>Michael Chen</span>
                    </div>
                    <div class="flex items-center justify-between mt-4 pt-3 border-t border-gray-200">
                      <div class="flex items-center gap-2"><span class="text-xs text-gray-500 bg-gray-100 px-2 py-0.5 rounded">HR</span><span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-orange-50 text-orange-600">High</span></div>
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500 group-hover:text-blue-600 group-hover:translate-x-1 transition-all"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg>
                    </div>
                  </a>

                  <!-- SOP Card 3 -->
                  <a class="group block bg-white rounded-xl border border-gray-200 p-5 shadow-sm hover:shadow-lg hover:border-blue-600/30 transition-all duration-300" href="#">
                    <div class="flex items-start justify-between mb-3">
                      <div class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-gray-500"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
                      </div>
                      <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-amber-50 text-amber-700"><span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Pending Approval</span>
                    </div>
                    <h3 class="font-heading font-semibold text-gray-900 mb-1 line-clamp-1 group-hover:text-blue-600 transition-colors">Data Backup &amp; Recovery Protocol</h3>
                    <p class="text-sm text-gray-500 line-clamp-2 mb-4 min-h-[2.5rem]">Procedures for automated daily backups, monthly recovery testing, and disaster recovery activation steps.</p>
                    <div class="flex items-center gap-4 text-xs text-gray-500">
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M8 2v4"></path><path d="M16 2v4"></path><rect width="18" height="18" x="3" y="4" rx="2"></rect><path d="M3 10h18"></path></svg>Jun 17, 2026</span>
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>Alex Rivera</span>
                    </div>
                    <div class="flex items-center justify-between mt-4 pt-3 border-t border-gray-200">
                      <div class="flex items-center gap-2"><span class="text-xs text-gray-500 bg-gray-100 px-2 py-0.5 rounded">IT</span><span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-red-50 text-red-600">Critical</span></div>
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500 group-hover:text-blue-600 group-hover:translate-x-1 transition-all"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg>
                    </div>
                  </a>

                  <!-- SOP Card 4 -->
                  <a class="group block bg-white rounded-xl border border-gray-200 p-5 shadow-sm hover:shadow-lg hover:border-blue-600/30 transition-all duration-300" href="#">
                    <div class="flex items-start justify-between mb-3">
                      <div class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-gray-500"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
                      </div>
                      <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-amber-50 text-amber-700"><span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Pending Approval</span>
                    </div>
                    <h3 class="font-heading font-semibold text-gray-900 mb-1 line-clamp-1 group-hover:text-blue-600 transition-colors">Quality Control Inspection Checklist</h3>
                    <p class="text-sm text-gray-500 line-clamp-2 mb-4 min-h-[2.5rem]">Standardized quality inspection procedures for incoming materials and finished products before shipment.</p>
                    <div class="flex items-center gap-4 text-xs text-gray-500">
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M8 2v4"></path><path d="M16 2v4"></path><rect width="18" height="18" x="3" y="4" rx="2"></rect><path d="M3 10h18"></path></svg>Jun 17, 2026</span>
                      <span class="flex items-center gap-1"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-3.5 h-3.5"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>Lisa Park</span>
                    </div>
                    <div class="flex items-center justify-between mt-4 pt-3 border-t border-gray-200">
                      <div class="flex items-center gap-2"><span class="text-xs text-gray-500 bg-gray-100 px-2 py-0.5 rounded">Quality</span><span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-orange-50 text-orange-600">High</span></div>
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500 group-hover:text-blue-600 group-hover:translate-x-1 transition-all"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg>
                    </div>
                  </a>
                </div>
              </div>

              <!-- Recent Activity Sidebar -->
              <div>
                <h2 class="font-heading font-semibold text-gray-900 text-lg mb-4">Recent Activity</h2>
                <div class="bg-white rounded-xl border border-gray-200 divide-y divide-gray-200 shadow-sm">
                  <div class="p-4">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"></polyline><polyline points="16 7 22 7 22 13"></polyline></svg>
                      </div>
                      <div class="min-w-0">
                        <p class="text-sm text-gray-900 font-medium line-clamp-1">Emergency Evacuation Procedure</p>
                        <p class="text-xs text-gray-500 mt-0.5">Submitted by Sarah Johnson</p>
                        <p class="text-xs text-gray-400 mt-1">in 4 hours</p>
                      </div>
                    </div>
                  </div>
                  <div class="p-4">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"></polyline><polyline points="16 7 22 7 22 13"></polyline></svg>
                      </div>
                      <div class="min-w-0">
                        <p class="text-sm text-gray-900 font-medium line-clamp-1">Emergency Evacuation Procedure</p>
                        <p class="text-xs text-gray-500 mt-0.5">Approved by David Kim</p>
                        <p class="text-xs text-gray-400 mt-1">in 4 hours</p>
                      </div>
                    </div>
                  </div>
                  <div class="p-4">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"></polyline><polyline points="16 7 22 7 22 13"></polyline></svg>
                      </div>
                      <div class="min-w-0">
                        <p class="text-sm text-gray-900 font-medium line-clamp-1">New Employee Onboarding Process</p>
                        <p class="text-xs text-gray-500 mt-0.5">Submitted by Michael Chen</p>
                        <p class="text-xs text-gray-400 mt-1">in 4 hours</p>
                      </div>
                    </div>
                  </div>
                  <div class="p-4">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"></polyline><polyline points="16 7 22 7 22 13"></polyline></svg>
                      </div>
                      <div class="min-w-0">
                        <p class="text-sm text-gray-900 font-medium line-clamp-1">Data Backup &amp; Recovery Protocol</p>
                        <p class="text-xs text-gray-500 mt-0.5">Submitted by Alex Rivera</p>
                        <p class="text-xs text-gray-400 mt-1">in 4 hours</p>
                      </div>
                    </div>
                  </div>
                  <div class="p-4">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-4 h-4 text-gray-500"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"></polyline><polyline points="16 7 22 7 22 13"></polyline></svg>
                      </div>
                      <div class="min-w-0">
                        <p class="text-sm text-gray-900 font-medium line-clamp-1">Customer Data Privacy Compliance</p>
                        <p class="text-xs text-gray-500 mt-0.5">Rejected by Legal Director</p>
                        <p class="text-xs text-gray-400 mt-1">in 4 hours</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
          </div>
        </main>
      </div>
    </div>

    <!-- Upload SOP & AI Modal -->
    <div id="uploadModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4 transition-opacity">
      <div class="bg-white rounded-xl shadow-xl w-full max-w-2xl max-h-[90vh] overflow-y-auto flex flex-col">
        <!-- Header -->
        <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between sticky top-0 bg-white z-10">
          <h2 class="text-xl font-bold text-gray-900 font-heading">Upload New SOP</h2>
          <button id="closeModalBtn" class="text-gray-400 hover:text-gray-600 hover:bg-gray-100 p-2 rounded-lg transition-colors">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
          </button>
        </div>
        
        <!-- Body -->
        <div class="p-6 space-y-6">
          <!-- File Drop Zone -->
          <div class="border-2 border-dashed border-gray-300 rounded-xl p-8 text-center hover:bg-gray-50 transition-colors border-blue-200 bg-blue-50/50">
            <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="mx-auto text-blue-500 mb-4"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" x2="12" y1="3" y2="15"></line></svg>
            <p class="text-sm font-medium text-gray-900 mb-1">Click to upload or drag and drop</p>
            <p class="text-xs text-gray-500">PDF, DOCX, or TXT (max. 10MB)</p>
          </div>

          <!-- AI Action Bar -->
          <div class="bg-gradient-to-r from-indigo-50 to-purple-50 rounded-lg p-4 border border-indigo-100 flex items-center justify-between">
            <div>
              <p class="text-sm font-semibold text-indigo-900">Let AI do the heavy lifting</p>
              <p class="text-xs text-indigo-700 mt-0.5">Scan your uploaded document to auto-fill the details below.</p>
            </div>
            <button id="aiScanBtn" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-md text-sm font-medium transition-colors flex items-center gap-2 shadow-sm">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"></path><path d="M5 3v4"></path><path d="M19 17v4"></path><path d="M3 5h4"></path><path d="M17 19h4"></path></svg>
              Auto-fill with AI
            </button>
          </div>

          <!-- Form Fields -->
          <form class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">SOP Title</label>
              <input type="text" id="sopTitle" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" placeholder="Enter title...">
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Category</label>
                <input type="text" id="sopCategory" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" placeholder="e.g. IT, HR, Safety">
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Priority</label>
                <select id="sopPriority" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all">
                  <option value="">Select priority...</option>
                  <option value="Low">Low</option>
                  <option value="Medium">Medium</option>
                  <option value="High">High</option>
                  <option value="Critical">Critical</option>
                </select>
              </div>
            </div>
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Description</label>
              <textarea id="sopDescription" rows="3" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all" placeholder="Brief summary of the SOP..."></textarea>
            </div>
          </form>
        </div>

        <!-- Footer -->
        <div class="px-6 py-4 border-t border-gray-200 flex justify-end gap-3 bg-gray-50 rounded-b-xl">
          <button id="cancelModalBtn" class="px-4 py-2 text-sm font-medium text-gray-700 bg-white border border-gray-300 rounded-lg hover:bg-gray-50 transition-colors">Cancel</button>
          <button id="saveSopBtn" class="px-4 py-2 text-sm font-medium text-white bg-blue-600 rounded-lg hover:bg-blue-700 transition-colors shadow-sm">Save Document</button>
        </div>
      </div>
    </div>

    <script>
      // --- DELETE FUNCTIONALITY ---
      // Inject Delete buttons into existing cards
      document.querySelectorAll('a.group').forEach(card => {
        const header = card.querySelector('.flex.items-start.justify-between');
        const statusBadge = header.querySelector('span.inline-flex');
        
        // Wrap the status badge and new delete button in a flex container
        const actionsDiv = document.createElement('div');
        actionsDiv.className = 'flex items-center gap-2 relative z-10';
        
        statusBadge.parentNode.insertBefore(actionsDiv, statusBadge);
        actionsDiv.appendChild(statusBadge);
        
        const deleteBtn = document.createElement('button');
        deleteBtn.className = 'p-1.5 text-gray-400 hover:text-red-600 hover:bg-red-50 rounded-md transition-colors bg-white/80 backdrop-blur-sm shadow-sm border border-gray-100';
        deleteBtn.innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"></path><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"></path><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"></path></svg>';
        deleteBtn.title = 'Delete SOP';
        
        deleteBtn.onclick = (e) => {
          e.preventDefault();
          e.stopPropagation();
          if(confirm('Are you sure you want to delete this SOP?')) {
            card.style.transition = 'all 0.2s ease';
            card.style.opacity = '0';
            card.style.transform = 'scale(0.95)';
            setTimeout(() => {
              card.remove();
              // Update total count on dashboard
              const totalEl = document.querySelector('.bg-blue-50').parentElement.nextElementSibling;
              totalEl.textContent = Math.max(0, parseInt(totalEl.textContent) - 1);
            }, 200);
          }
        };
        actionsDiv.appendChild(deleteBtn);
      });

      // --- MODAL & AI FUNCTIONALITY ---
      const uploadBtn = document.getElementById('uploadBtn');
      const uploadModal = document.getElementById('uploadModal');
      const closeModalBtn = document.getElementById('closeModalBtn');
      const cancelModalBtn = document.getElementById('cancelModalBtn');
      const saveSopBtn = document.getElementById('saveSopBtn');
      const aiScanBtn = document.getElementById('aiScanBtn');

      function openModal(e) {
        if(e) e.preventDefault();
        uploadModal.classList.remove('hidden');
        // Reset form
        document.getElementById('sopTitle').value = '';
        document.getElementById('sopCategory').value = '';
        document.getElementById('sopPriority').value = '';
        document.getElementById('sopDescription').value = '';
      }

      function closeModal() {
        uploadModal.classList.add('hidden');
      }

      uploadBtn.addEventListener('click', openModal);
      closeModalBtn.addEventListener('click', closeModal);
      cancelModalBtn.addEventListener('click', closeModal);

      // Simulate AI Auto-fill
      aiScanBtn.addEventListener('click', () => {
        // Loading state
        const originalContent = aiScanBtn.innerHTML;
        aiScanBtn.innerHTML = '<svg class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg> Scanning Document...';
        aiScanBtn.classList.add('opacity-90', 'cursor-wait');
        aiScanBtn.disabled = true;

        // Mock API delay
        setTimeout(() => {
          // Populate fields
          document.getElementById('sopTitle').value = "Incident Response & Security Protocol";
          document.getElementById('sopCategory').value = "IT Security";
          document.getElementById('sopPriority').value = "Critical";
          document.getElementById('sopDescription').value = "Standard operating procedure detailing the immediate actions, escalation paths, and remediation steps required when a cybersecurity incident is detected.";
          
          // Success state
          aiScanBtn.innerHTML = '✓ AI Auto-filled Successfully';
          aiScanBtn.classList.remove('bg-indigo-600', 'hover:bg-indigo-700');
          aiScanBtn.classList.add('bg-emerald-500', 'hover:bg-emerald-600');
          
          setTimeout(() => {
            aiScanBtn.innerHTML = originalContent;
            aiScanBtn.disabled = false;
            aiScanBtn.classList.remove('opacity-90', 'cursor-wait', 'bg-emerald-500', 'hover:bg-emerald-600');
            aiScanBtn.classList.add('bg-indigo-600', 'hover:bg-indigo-700');
          }, 2500);
        }, 1500);
      });

      // Save SOP Simulation
      saveSopBtn.addEventListener('click', () => {
        if(!document.getElementById('sopTitle').value) {
          alert("Please fill in the SOP details or use the AI scan.");
          return;
        }
        alert("SOP Saved Successfully!");
        closeModal();
      });
    </script>
  </div>
</body>
</html>
