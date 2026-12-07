<template>
  <div class="min-h-screen bg-[#FAF8F5] text-[#1A1917] flex flex-col font-sans">
    <!-- Top Navigation Bar (Strict 1-Row, 3-Zone Contract) -->
    <header class="sticky top-0 z-30 bg-[#FAF8F5]/95 backdrop-blur-md border-b border-[#E5E0D8]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4 sm:gap-8">
        <!-- Zone 1: Single Wordmark -->
        <a
          href="#"
          @click.prevent="goToCatalog"
          class="font-display text-2xl font-semibold tracking-tight text-[#1A1917] whitespace-nowrap shrink-0"
        >
          Coursepay
        </a>

        <!-- Zone 2: Clean Single-Line Navigation Links -->
        <nav aria-label="Primary navigation" class="flex items-center gap-4 sm:gap-7 text-xs sm:text-sm font-medium">
          <button
            @click="goToCatalog"
            :class="[
              !showContact
                ? 'text-[#1A1917] border-b-2 border-[#1B4D3E]'
                : 'text-[#5C5852] hover:text-[#1A1917] border-b-2 border-transparent',
              'py-1 transition-colors whitespace-nowrap shrink-0 cursor-pointer'
            ]"
          >
            Activities
          </button>
          <a
            href="#parent-reviews"
            @click="navigateToReviews"
            class="py-1 text-[#5C5852] hover:text-[#1A1917] border-b-2 border-transparent transition-colors whitespace-nowrap shrink-0"
          >
            Reviews
          </a>
          <button
            @click="openContact"
            :class="[
              showContact
                ? 'text-[#1A1917] border-b-2 border-[#1B4D3E]'
                : 'text-[#5C5852] hover:text-[#1A1917] border-b-2 border-transparent',
              'py-1 transition-colors whitespace-nowrap shrink-0 cursor-pointer'
            ]"
          >
            Contact
          </button>
        </nav>

        <!-- Zone 3: 1 Primary Action (Enrolment Bag Drawer Trigger) -->
        <div class="flex items-center shrink-0">
          <button
            @click="showCart = true"
            :class="[
              cartTotalQuantity > 0
                ? 'bg-[#1B4D3E] text-white hover:bg-[#143B2F]'
                : 'bg-[#FFFFFF] text-[#1A1917] border border-[#D8D1C5] hover:bg-[#F2EFE9]',
              'px-3.5 sm:px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg transition-colors duration-150 flex items-center gap-2 whitespace-nowrap shrink-0 cursor-pointer'
            ]"
            aria-label="Open enrolment bag"
          >
            <ShoppingBag class="w-4 h-4 shrink-0" />
            <span>Bag</span>
            <span
              class="px-1.5 py-0.5 text-xs font-mono font-semibold rounded tabular-nums"
              :class="cartTotalQuantity > 0 ? 'bg-white/20 text-white' : 'bg-[#F2EFE9] text-[#5C5852]'"
            >
              {{ cartTotalQuantity }}
            </span>
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main class="flex-1">
      <!-- VIEW A: Contact Page -->
      <div v-if="showContact" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14">
        <div class="mb-8">
          <button
            @click="showContact = false"
            class="text-xs font-semibold text-[#1B4D3E] hover:text-[#143B2F] inline-flex items-center gap-1.5 transition-colors cursor-pointer"
          >
            <ArrowLeft class="w-3.5 h-3.5" />
            <span>Back to Activities Catalog</span>
          </button>
        </div>

        <div class="max-w-3xl mb-10 space-y-3">
          <p class="text-xs font-medium text-[#5C5852]">
            Coursepay Coordination Desk &middot; Parent &amp; Enrolment Support
          </p>
          <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-semibold tracking-tight text-[#1A1917] text-balance leading-[1.1]">
            Speak with our London academy coordinators.
          </h1>
          <p class="text-sm sm:text-base text-[#5C5852] text-pretty leading-relaxed">
            Questions about upcoming term dates, tutor credentials, sibling bursaries, or learning accommodations? Send us a note and a coordinator will reply within one working day.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
          <!-- Left Column: Direct Message Form -->
          <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-xl border border-[#E5E0D8] space-y-6">
            <div>
              <h2 class="font-display text-xl font-semibold text-[#1A1917]">
                Send a Direct Inquiry
              </h2>
              <p class="text-xs text-[#5C5852] mt-1">
                Messages are logged directly to our enrolment registry with a reference ID.
              </p>
            </div>

            <!-- Contact Confirmation Banner -->
            <div
              v-if="contactSuccess"
              class="p-5 bg-[#EEF5F2] border border-[#BBD6CB] rounded-xl space-y-3"
            >
              <div class="flex items-start gap-3 text-[#143B2F]">
                <CheckCircle2 class="w-5 h-5 text-[#1B4D3E] shrink-0 mt-0.5" />
                <div>
                  <h3 class="text-sm font-semibold">Message Received</h3>
                  <p class="text-xs text-[#2B5346] mt-1 leading-relaxed">
                    {{ contactSuccess.message }}
                  </p>
                  <p class="text-xs font-mono text-[#143B2F] mt-2">
                    Reference: <span class="font-semibold">{{ contactSuccess.inquiryId }}</span>
                  </p>
                </div>
              </div>
              <button
                @click="contactSuccess = null"
                class="px-4 py-2 text-xs font-semibold bg-[#1B4D3E] text-white rounded-lg hover:bg-[#143B2F] transition-colors cursor-pointer"
              >
                Send Another Inquiry
              </button>
            </div>

            <form v-else @submit.prevent="submitContact" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="contact-name" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                    Full Name <span class="text-rose-700">*</span>
                  </label>
                  <div class="relative">
                    <input
                      id="contact-name"
                      v-model="contactForm.name"
                      @input="touchContactField('name')"
                      type="text"
                      placeholder="e.g. Sarah Jenkins"
                      class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                      :class="[
                        isContactNameValid
                          ? 'border-[#1B4D3E]'
                          : contactTouched.name && contactForm.name
                            ? 'border-rose-600'
                            : 'border-[#D8D1C5]'
                      ]"
                    />
                    <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
                      <CheckCircle2 v-if="isContactNameValid" class="w-4 h-4 text-[#1B4D3E]" />
                      <AlertCircle v-else-if="contactTouched.name && contactForm.name" class="w-4 h-4 text-rose-600" />
                    </div>
                  </div>
                  <p v-if="contactTouched.name && !isContactNameValid" class="text-[11px] text-rose-700 mt-1">
                    Use letters and spaces only (minimum 2 characters).
                  </p>
                </div>

                <div>
                  <label for="contact-email" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                    Email Address <span class="text-rose-700">*</span>
                  </label>
                  <div class="relative">
                    <input
                      id="contact-email"
                      v-model="contactForm.email"
                      @input="touchContactField('email')"
                      type="email"
                      placeholder="e.g. sarah@example.co.uk"
                      class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                      :class="[
                        isContactEmailValid
                          ? 'border-[#1B4D3E]'
                          : contactTouched.email && contactForm.email
                            ? 'border-rose-600'
                            : 'border-[#D8D1C5]'
                      ]"
                    />
                    <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
                      <CheckCircle2 v-if="isContactEmailValid" class="w-4 h-4 text-[#1B4D3E]" />
                      <AlertCircle v-else-if="contactTouched.email && contactForm.email" class="w-4 h-4 text-rose-600" />
                    </div>
                  </div>
                  <p v-if="contactTouched.email && !isContactEmailValid" class="text-[11px] text-rose-700 mt-1">
                    Enter a valid email address.
                  </p>
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="contact-phone" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                    Telephone <span class="text-[#5C5852] font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    v-model="contactForm.phone"
                    @input="touchContactField('phone')"
                    type="tel"
                    placeholder="e.g. 07911123456"
                    class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                    :class="[
                      contactTouched.phone && !isContactPhoneValid
                        ? 'border-rose-600'
                        : 'border-[#D8D1C5]'
                    ]"
                  />
                  <p v-if="contactTouched.phone && !isContactPhoneValid" class="text-[11px] text-rose-700 mt-1">
                    Digits only (minimum 8 digits).
                  </p>
                </div>

                <div>
                  <label for="contact-topic" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                    Inquiry Topic
                  </label>
                  <select
                    id="contact-topic"
                    v-model="contactForm.subject"
                    class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border border-[#D8D1C5] rounded-lg focus:outline-none transition-colors"
                  >
                    <option value="Enrolment Assistance">Enrolment &amp; Cohort Placement</option>
                    <option value="Cohort Schedule & Location">Timetables &amp; London Campuses</option>
                    <option value="Sibling Bursaries & Discounts">Sibling Bursaries</option>
                    <option value="Special Accommodations">Learning Accommodations</option>
                    <option value="Tutor Safeguarding & DBS">Tutor Safeguarding &amp; DBS</option>
                    <option value="General Question">General Inquiry</option>
                  </select>
                </div>
              </div>

              <div>
                <div class="flex items-center justify-between mb-1.5">
                  <label for="contact-message" class="block text-xs font-semibold text-[#1A1917]">
                    Message <span class="text-rose-700">*</span>
                  </label>
                  <span class="text-[11px] text-[#5C5852] tabular-nums">
                    {{ contactForm.message.trim().length }} / 10 min characters
                  </span>
                </div>
                <textarea
                  id="contact-message"
                  v-model="contactForm.message"
                  @input="touchContactField('message')"
                  rows="4"
                  placeholder="Share the student's age, preferred London borough, or questions about a specific teacher or syllabus."
                  class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                  :class="[
                    isContactMessageValid
                      ? 'border-[#1B4D3E]'
                      : contactTouched.message && contactForm.message
                        ? 'border-rose-600'
                        : 'border-[#D8D1C5]'
                  ]"
                ></textarea>
                <p v-if="contactTouched.message && !isContactMessageValid" class="text-[11px] text-rose-700 mt-1">
                  Please write at least 10 characters.
                </p>
              </div>

              <div v-if="contactError" class="p-3 bg-rose-50 border border-rose-200 text-rose-800 rounded-lg text-xs flex items-center gap-2">
                <AlertCircle class="w-4 h-4 shrink-0 text-rose-700" />
                <span>{{ contactError }}</span>
              </div>

              <button
                type="submit"
                :disabled="!canSubmitContact || contactSending"
                :class="[
                  canSubmitContact && !contactSending
                    ? 'bg-[#1B4D3E] text-white hover:bg-[#143B2F] cursor-pointer'
                    : 'bg-[#F2EFE9] text-[#9A948C] cursor-not-allowed border border-[#E5E0D8]',
                  'w-full py-3 px-5 text-sm font-semibold rounded-lg transition-colors flex items-center justify-center gap-2'
                ]"
              >
                <Send v-if="canSubmitContact && !contactSending" class="w-4 h-4" />
                <div v-if="contactSending" class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></div>
                <span>{{ contactSending ? 'Sending Inquiry...' : 'Send Message' }}</span>
              </button>
            </form>
          </div>

          <!-- Right Column: Coordinator Desk & FAQs -->
          <div class="lg:col-span-5 space-y-6">
            <div class="bg-white p-6 rounded-xl border border-[#E5E0D8] space-y-5">
              <div>
                <h3 class="font-display text-lg font-semibold text-[#1A1917]">
                  Coordinator Desk
                </h3>
                <p class="text-xs text-[#5C5852] mt-1">
                  Direct office lines for urgent cohort and safeguarding inquiries.
                </p>
              </div>

              <div class="space-y-4 text-xs text-[#5C5852]">
                <div class="flex items-start gap-3">
                  <Mail class="w-4 h-4 text-[#1B4D3E] shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold text-[#1A1917] block">Enrolment Email</span>
                    <a href="mailto:enrolments@educlub.ac.uk" class="text-[#1B4D3E] hover:underline">
                      enrolments@educlub.ac.uk
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3 border-t border-[#F2EFE9] pt-4">
                  <Phone class="w-4 h-4 text-[#1B4D3E] shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold text-[#1A1917] block">Telephone Helpline</span>
                    <span class="font-mono text-[#1A1917]">+44 (0) 20 7946 0921</span>
                    <span class="block text-[11px] text-[#5C5852] mt-0.5">Mon&ndash;Fri, 08:30 &ndash; 18:30 GMT</span>
                  </div>
                </div>

                <div class="flex items-start gap-3 border-t border-[#F2EFE9] pt-4">
                  <MapPin class="w-4 h-4 text-[#1B4D3E] shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold text-[#1A1917] block">Hendon Central Hub</span>
                    <span>The Burroughs, Hendon, London NW4 4BQ</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-[#F2EFE9] p-6 rounded-xl border border-[#E5E0D8] space-y-4">
              <h3 class="font-display text-base font-semibold text-[#1A1917]">
                Common Parent Questions
              </h3>

              <div class="space-y-3 text-xs">
                <div>
                  <h4 class="font-semibold text-[#1A1917]">Can I transfer sessions between boroughs?</h4>
                  <p class="text-[#5C5852] mt-1 leading-relaxed">
                    Yes, transfers are arranged with 48 hours' notice before the session, subject to cohort space availability.
                  </p>
                </div>

                <div class="border-t border-[#E5E0D8] pt-3">
                  <h4 class="font-semibold text-[#1A1917]">Are materials and equipment provided?</h4>
                  <p class="text-[#5C5852] mt-1 leading-relaxed">
                    Robotics hardware, art supplies, lab apparatus, and musical instruments are provided at every campus.
                  </p>
                </div>

                <div class="border-t border-[#E5E0D8] pt-3">
                  <h4 class="font-semibold text-[#1A1917]">Why is each cohort capped at 5 students?</h4>
                  <p class="text-[#5C5852] mt-1 leading-relaxed">
                    Keeping groups small ensures every student receives direct individual feedback from their specialist teacher.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- VIEW B: Primary Catalog Experience -->
      <div v-else class="pb-20">
        <!-- Editorial Split Hero -->
        <section class="border-b border-[#E5E0D8] bg-[#FAF8F5]">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 lg:py-16">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-stretch">
              <!-- Left Column: Display Typography & Search -->
              <div class="lg:col-span-6 flex flex-col justify-between space-y-8 py-1">
                <div class="space-y-5">
                  <p class="text-xs sm:text-sm font-medium text-[#5C5852]">
                    London After-School Network &middot; Ages 6&ndash;16
                  </p>

                  <h1 class="font-display text-4xl sm:text-5xl font-semibold tracking-tight text-[#1A1917] text-balance leading-[1.08]">
                    After-school classes led by London specialists.
                  </h1>

                  <p class="text-base text-[#5C5852] max-w-xl text-pretty leading-relaxed">
                    Small-group enrichment in mathematics, robotics, fine arts, chess, music, and athletics. Real-time cohort availability across ten London neighbourhoods.
                  </p>

                  <!-- Unified Search + Explore Control -->
                  <div class="pt-1 flex flex-col sm:flex-row items-stretch sm:items-center gap-3 max-w-xl">
                    <div class="relative flex-1">
                      <Search class="w-4 h-4 text-[#5C5852] absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" />
                      <input
                        v-model="searchQuery"
                        @input="handleSearchInput"
                        type="text"
                        placeholder="Search subject, teacher, or borough..."
                        aria-label="Search activities by subject, teacher, or location"
                        class="w-full pl-10 pr-9 py-2.5 text-sm bg-white border border-[#D8D1C5] rounded-lg focus:outline-none focus:border-[#1B4D3E] transition-colors placeholder:text-[#8E887F]"
                      />
                      <button
                        v-if="searchQuery"
                        @click="clearSearch"
                        class="absolute right-3 top-1/2 -translate-y-1/2 text-[#5C5852] hover:text-[#1A1917] cursor-pointer"
                        aria-label="Clear search"
                      >
                        <X class="w-4 h-4" />
                      </button>
                    </div>
                    <button
                      @click="scrollToActivities"
                      class="px-5 py-2.5 text-sm font-semibold bg-[#1B4D3E] text-white rounded-lg hover:bg-[#143B2F] transition-colors whitespace-nowrap shrink-0 cursor-pointer"
                    >
                      Browse Classes
                    </button>
                  </div>
                </div>

                <!-- Hairline Proof Strip -->
                <div class="border-t border-[#E5E0D8] pt-6 grid grid-cols-3 gap-4 sm:gap-6">
                  <div>
                    <div class="font-display text-xl sm:text-2xl font-semibold text-[#1A1917] tabular-nums">5 max</div>
                    <div class="text-xs text-[#5C5852] mt-0.5">Students per cohort</div>
                  </div>
                  <div class="border-l border-[#E5E0D8] pl-4 sm:pl-6">
                    <div class="font-display text-xl sm:text-2xl font-semibold text-[#1A1917] tabular-nums">10 hubs</div>
                    <div class="text-xs text-[#5C5852] mt-0.5">London campuses</div>
                  </div>
                  <div class="border-l border-[#E5E0D8] pl-4 sm:pl-6">
                    <div class="font-display text-xl sm:text-2xl font-semibold text-[#1A1917] tabular-nums">4.9 / 5</div>
                    <div class="text-xs text-[#5C5852] mt-0.5">Parent satisfaction</div>
                  </div>
                </div>
              </div>

              <!-- Right Column: Full-Height Editorial Photography -->
              <div class="lg:col-span-6">
                <div class="relative rounded-2xl overflow-hidden bg-[#EAE5DC] border border-[#E5E0D8] min-h-[300px] lg:h-full">
                  <img
                    :src="heroCampusImg"
                    alt="Students collaborating with a specialist mentor in a sunlit London workshop"
                    referrerPolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="handleImageError"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent flex flex-col justify-end p-6 sm:p-8 text-white">
                    <p class="text-xs font-medium text-[#E5E0D8]">
                      Spring &amp; Summer Term &middot; Live Space Allocation
                    </p>
                    <h2 class="font-display text-2xl font-semibold mt-1 text-balance">
                      Hands-on mentorship after school hours
                    </h2>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Catalog Studio: Left Filter & Sort Rail + Right Editorial Card Grid -->
        <section id="activities-section" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-10 lg:pt-14">
          <!-- Section Heading & Live Summary -->
          <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 pb-6 border-b border-[#E5E0D8]">
            <div>
              <h2 class="font-display text-2xl sm:text-3xl font-semibold tracking-tight text-[#1A1917]">
                Weekly Classes &amp; Clubs
              </h2>
              <p class="text-xs sm:text-sm text-[#5C5852] mt-1">
                Filter by discipline or borough, or sort by subject, teacher, location, price, or available spaces.
              </p>
            </div>
            <div class="flex items-center gap-4 text-xs text-[#5C5852] shrink-0">
              <span>
                Showing <strong class="text-[#1A1917] tabular-nums">{{ filteredAndSortedLessons.length }}</strong> of
                <span class="tabular-nums">{{ lessons.length }}</span> classes
              </span>
              <button
                v-if="hasActiveFilters"
                @click="resetAllFilters"
                class="font-semibold text-[#1B4D3E] hover:underline whitespace-nowrap cursor-pointer"
              >
                Reset all
              </button>
            </div>
          </div>

          <div class="pt-8 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Left Sticky Filter & Sort Sidebar -->
            <aside class="lg:col-span-3 space-y-6 lg:sticky lg:top-24">
              <!-- Sort Controls Panel -->
              <div class="bg-white p-5 rounded-xl border border-[#E5E0D8] space-y-4">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-semibold text-[#1A1917] flex items-center gap-2">
                    <SlidersHorizontal class="w-3.5 h-3.5 text-[#1B4D3E]" />
                    <span>Sort Classes</span>
                  </span>
                  <span class="text-[11px] text-[#5C5852]">{{ sortOrder === 'asc' ? 'A–Z / Low' : 'Z–A / High' }}</span>
                </div>

                <!-- Sort Attributes (including Teacher!) -->
                <div class="space-y-1">
                  <button
                    v-for="attr in sortAttributes"
                    :key="attr.key"
                    @click="sortKey = attr.key"
                    :class="[
                      sortKey === attr.key
                        ? 'bg-[#EEF5F2] text-[#143B2F] font-semibold'
                        : 'text-[#5C5852] hover:bg-[#FAF8F5] hover:text-[#1A1917]',
                      'w-full px-3 py-2 text-xs rounded-lg transition-colors flex items-center justify-between cursor-pointer whitespace-nowrap'
                    ]"
                  >
                    <span>{{ attr.label }}</span>
                    <Check v-if="sortKey === attr.key" class="w-3.5 h-3.5 text-[#1B4D3E]" />
                  </button>
                </div>

                <!-- Sort Order Segmented Toggle -->
                <div class="grid grid-cols-2 gap-1 p-1 bg-[#F2EFE9] rounded-lg">
                  <button
                    @click="sortOrder = 'asc'"
                    :class="[
                      sortOrder === 'asc'
                        ? 'bg-white text-[#1A1917] font-semibold shadow-xs'
                        : 'text-[#5C5852] hover:text-[#1A1917]',
                      'py-1.5 px-2 text-xs rounded-md transition-colors flex items-center justify-center gap-1 cursor-pointer whitespace-nowrap'
                    ]"
                  >
                    <ArrowUp class="w-3.5 h-3.5" />
                    <span>Ascending</span>
                  </button>
                  <button
                    @click="sortOrder = 'desc'"
                    :class="[
                      sortOrder === 'desc'
                        ? 'bg-white text-[#1A1917] font-semibold shadow-xs'
                        : 'text-[#5C5852] hover:text-[#1A1917]',
                      'py-1.5 px-2 text-xs rounded-md transition-colors flex items-center justify-center gap-1 cursor-pointer whitespace-nowrap'
                    ]"
                  >
                    <ArrowDown class="w-3.5 h-3.5" />
                    <span>Descending</span>
                  </button>
                </div>
              </div>

              <!-- Subject Area Filter -->
              <div class="bg-white p-5 rounded-xl border border-[#E5E0D8] space-y-3">
                <h3 class="text-xs font-semibold text-[#1A1917]">Discipline</h3>
                <div class="flex flex-wrap lg:flex-col gap-1.5 lg:gap-1">
                  <button
                    v-for="cat in categoryFilters"
                    :key="cat"
                    @click="selectedCategory = cat; filterLessons()"
                    :class="[
                      selectedCategory === cat
                        ? 'bg-[#1B4D3E] text-white font-semibold'
                        : 'bg-[#FAF8F5] lg:bg-transparent text-[#5C5852] hover:bg-[#FAF8F5] hover:text-[#1A1917]',
                      'px-3 py-1.5 lg:py-2 text-xs rounded-lg transition-colors flex items-center justify-between gap-2 cursor-pointer whitespace-nowrap'
                    ]"
                  >
                    <span>{{ cat }}</span>
                    <span
                      class="text-[11px] tabular-nums"
                      :class="selectedCategory === cat ? 'text-white/80' : 'text-[#8E887F]'"
                    >
                      {{ getCategoryCount(cat) }}
                    </span>
                  </button>
                </div>
              </div>

              <!-- Borough Filter -->
              <div class="bg-white p-5 rounded-xl border border-[#E5E0D8] space-y-3">
                <div class="flex items-center justify-between">
                  <h3 class="text-xs font-semibold text-[#1A1917]">London Borough</h3>
                  <button
                    v-if="selectedLocation !== 'All'"
                    @click="selectedLocation = 'All'; filterLessons()"
                    class="text-[11px] text-[#1B4D3E] hover:underline cursor-pointer"
                  >
                    All
                  </button>
                </div>
                <div class="flex flex-wrap gap-1.5">
                  <button
                    v-for="loc in locationFilters"
                    :key="loc"
                    @click="selectedLocation = loc; filterLessons()"
                    :class="[
                      selectedLocation === loc
                        ? 'bg-[#1A1917] text-white font-semibold'
                        : 'bg-[#F2EFE9] text-[#5C5852] hover:text-[#1A1917] hover:bg-[#E7E2D8]',
                      'px-2.5 py-1.5 text-xs rounded-md transition-colors cursor-pointer whitespace-nowrap'
                    ]"
                  >
                    {{ loc }}
                  </button>
                </div>
              </div>
            </aside>

            <!-- Right Main Activity Grid -->
            <div class="lg:col-span-9 space-y-6">
              <!-- Active Search/Filter Summary Bar (only when filtered) -->
              <div
                v-if="hasActiveFilters"
                class="flex flex-wrap items-center justify-between gap-3 px-4 py-3 bg-[#F2EFE9] rounded-xl border border-[#E5E0D8] text-xs"
              >
                <div class="flex flex-wrap items-center gap-2 text-[#5C5852]">
                  <span>Active filters:</span>
                  <span v-if="searchQuery" class="font-semibold text-[#1A1917]">
                    &ldquo;{{ searchQuery }}&rdquo;
                  </span>
                  <span v-if="selectedCategory !== 'All'" class="font-semibold text-[#1A1917]">
                    {{ selectedCategory }}
                  </span>
                  <span v-if="selectedLocation !== 'All'" class="font-semibold text-[#1A1917]">
                    {{ selectedLocation }}
                  </span>
                </div>
                <button
                  @click="resetAllFilters"
                  class="font-semibold text-[#1B4D3E] hover:underline cursor-pointer"
                >
                  Clear filters
                </button>
              </div>

              <!-- Loading State -->
              <div v-if="loading" class="py-20 text-center bg-white rounded-xl border border-[#E5E0D8]">
                <div class="inline-block animate-spin rounded-full h-8 w-8 border-2 border-[#1B4D3E] border-t-transparent"></div>
                <p class="mt-3 text-sm text-[#5C5852]">Loading live cohort availability...</p>
              </div>

              <!-- Empty State -->
              <div v-else-if="filteredAndSortedLessons.length === 0" class="py-16 px-6 text-center bg-white rounded-xl border border-[#E5E0D8] space-y-3">
                <BookOpen class="w-9 h-9 text-[#8E887F] mx-auto" />
                <h3 class="font-display text-xl font-semibold text-[#1A1917]">No matching classes found</h3>
                <p class="text-xs sm:text-sm text-[#5C5852] max-w-md mx-auto">
                  Try clearing your current search or switching boroughs to explore all ten weekly enrichment sessions.
                </p>
                <button
                  @click="resetAllFilters"
                  class="mt-2 px-4 py-2 text-xs font-semibold bg-[#1B4D3E] text-white rounded-lg hover:bg-[#143B2F] transition-colors cursor-pointer"
                >
                  Show All Classes
                </button>
              </div>

              <!-- 2-Column Editorial Grid -->
              <div v-else class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <article
                  v-for="lesson in filteredAndSortedLessons"
                  :key="lesson._id"
                  class="bg-white rounded-xl border border-[#E5E0D8] overflow-hidden flex flex-col justify-between transition-transform duration-200 hover:-translate-y-0.5 hover:shadow-md"
                >
                  <div>
                    <!-- Clean 4:3 Photography Slot (No Floating Badge Sandwiches) -->
                    <button
                      type="button"
                      @click="selectedLesson = lesson"
                      class="w-full aspect-4/3 bg-[#EAE5DC] overflow-hidden block text-left cursor-pointer group focus:outline-none"
                    >
                      <img
                        :src="lesson.image"
                        :alt="lesson.subject"
                        referrerPolicy="no-referrer"
                        class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-103"
                        @error="handleImageError"
                      />
                    </button>

                    <!-- Unboxed Editorial Metadata & Content -->
                    <div class="p-6 space-y-3">
                      <div class="flex items-center justify-between gap-2 text-xs text-[#5C5852]">
                        <span class="truncate">{{ lesson.category }} &middot; {{ lesson.dayTime }}</span>
                        <span class="inline-flex items-center gap-1 shrink-0 font-medium text-[#1A1917] tabular-nums">
                          <Star class="w-3.5 h-3.5 text-amber-600 fill-amber-500" />
                          <span>{{ (lesson.rating || 4.8).toFixed(1) }}</span>
                        </span>
                      </div>

                      <div>
                        <button
                          type="button"
                          @click="selectedLesson = lesson"
                          class="text-left cursor-pointer group"
                        >
                          <h3 class="font-display text-xl font-semibold text-[#1A1917] group-hover:text-[#1B4D3E] transition-colors leading-snug">
                            {{ lesson.subject }}
                          </h3>
                        </button>

                        <div class="flex flex-wrap items-center gap-x-3 gap-y-1 text-xs text-[#5C5852] mt-1.5">
                          <span class="inline-flex items-center gap-1.5 font-medium text-[#1A1917]">
                            <User class="w-3.5 h-3.5 text-[#1B4D3E]" />
                            <span>{{ lesson.teacher || 'Coursepay Instructor' }}</span>
                          </span>
                          <span aria-hidden="true">&middot;</span>
                          <span class="inline-flex items-center gap-1">
                            <MapPin class="w-3.5 h-3.5 text-[#8E887F]" />
                            <span>{{ lesson.location }}</span>
                          </span>
                        </div>
                      </div>

                      <p class="text-sm text-[#5C5852] line-clamp-2 leading-relaxed">
                        {{ lesson.description }}
                      </p>
                    </div>
                  </div>

                  <!-- Card Action Footer -->
                  <div class="px-6 py-4 border-t border-[#F0ECE4] bg-[#FDFCFA] flex items-center justify-between gap-3">
                    <div>
                      <div class="flex items-baseline gap-1">
                        <span class="text-lg font-bold text-[#1A1917] tabular-nums">&pound;{{ lesson.price }}</span>
                        <span class="text-xs text-[#5C5852]">/ session</span>
                      </div>
                      <div class="text-xs font-medium mt-0.5 flex items-center gap-1.5 tabular-nums">
                        <CheckCircle2 v-if="lesson.spaces > 1" class="w-3.5 h-3.5 text-[#1B4D3E]" />
                        <AlertCircle v-else-if="lesson.spaces === 1" class="w-3.5 h-3.5 text-amber-700" />
                        <AlertCircle v-else class="w-3.5 h-3.5 text-rose-700" />

                        <span v-if="lesson.spaces > 1" class="text-[#1B4D3E]">
                          {{ lesson.spaces }} spaces available
                        </span>
                        <span v-else-if="lesson.spaces === 1" class="text-amber-800">
                          Only 1 space left
                        </span>
                        <span v-else class="text-rose-800">
                          Cohort full
                        </span>
                      </div>
                    </div>

                    <div class="flex items-center gap-2 shrink-0">
                      <button
                        type="button"
                        @click="selectedLesson = lesson"
                        class="px-3 py-2 text-xs font-medium text-[#5C5852] hover:text-[#1A1917] border border-[#D8D1C5] rounded-lg hover:bg-[#F2EFE9] transition-colors whitespace-nowrap cursor-pointer"
                      >
                        Details
                      </button>
                      <button
                        type="button"
                        @click="addToCart(lesson)"
                        :disabled="lesson.spaces <= 0"
                        :class="[
                          lesson.spaces > 0
                            ? 'bg-[#1B4D3E] text-white hover:bg-[#143B2F] cursor-pointer'
                            : 'bg-[#F2EFE9] text-[#9A948C] cursor-not-allowed border border-[#E5E0D8]',
                          'px-4 py-2 text-xs font-semibold rounded-lg transition-colors duration-150 flex items-center gap-1.5 whitespace-nowrap'
                        ]"
                      >
                        <Plus v-if="lesson.spaces > 0" class="w-3.5 h-3.5" />
                        <span>
                          {{
                            lesson.spaces <= 0
                              ? 'Sold Out'
                              : getInCartQuantity(lesson._id) > 0
                                ? `Add (${getInCartQuantity(lesson._id)})`
                                : 'Reserve'
                          }}
                        </span>
                      </button>
                    </div>
                  </div>
                </article>
              </div>
            </div>
          </div>
        </section>

        <!-- Parent Reviews Section (Warm Linen Editorial Proof) -->
        <section id="parent-reviews" class="mt-20 bg-[#F2EFE9] border-y border-[#E5E0D8] py-16">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
              <div class="max-w-2xl">
                <p class="text-xs font-medium text-[#5C5852]">Parent Perspectives</p>
                <h2 class="font-display text-2xl sm:text-3xl font-semibold tracking-tight text-[#1A1917] mt-1">
                  Trusted by families across ten London boroughs
                </h2>
              </div>
              <div class="text-xs text-[#5C5852] tabular-nums">
                <strong class="text-[#1A1917] text-sm">4.9 / 5.0</strong> average rating across 317 verified parent reviews
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
              <blockquote class="bg-white p-6 rounded-xl border border-[#E5E0D8] flex flex-col justify-between space-y-5">
                <p class="text-sm text-[#1A1917] leading-relaxed">
                  &ldquo;Before joining Mr. Osei&rsquo;s Robotics class in Camden, my daughter was hesitant with coding. With only five students in the room, she built and programmed her own sensor rover within a single term.&rdquo;
                </p>
                <footer class="border-t border-[#F0ECE4] pt-4 text-xs">
                  <div class="font-semibold text-[#1A1917]">Dr. Sarah Jenkins</div>
                  <div class="text-[#5C5852] mt-0.5">Parent &middot; Camden Robotics Cohort</div>
                </footer>
              </blockquote>

              <blockquote class="bg-white p-6 rounded-xl border border-[#E5E0D8] flex flex-col justify-between space-y-5">
                <p class="text-sm text-[#1A1917] leading-relaxed">
                  &ldquo;Booking takes thirty seconds and space counts update immediately. My son looked forward to Mr. Novak&rsquo;s Westminster chess sessions every Monday and went on to win his primary school tournament.&rdquo;
                </p>
                <footer class="border-t border-[#F0ECE4] pt-4 text-xs">
                  <div class="font-semibold text-[#1A1917]">Marcus Thorne</div>
                  <div class="text-[#5C5852] mt-0.5">Parent &middot; Westminster Chess Club</div>
                </footer>
              </blockquote>

              <blockquote class="bg-white p-6 rounded-xl border border-[#E5E0D8] flex flex-col justify-between space-y-5">
                <p class="text-sm text-[#1A1917] leading-relaxed">
                  &ldquo;Dr. Nair brings genuine laboratory discipline and warmth to Greenwich Science Explorers. Every week comes with thoughtful experiments and clear communication for parents.&rdquo;
                </p>
                <footer class="border-t border-[#F0ECE4] pt-4 text-xs">
                  <div class="font-semibold text-[#1A1917]">Elena Rostova</div>
                  <div class="text-[#5C5852] mt-0.5">Parent &middot; Greenwich Science Lab</div>
                </footer>
              </blockquote>
            </div>
          </div>
        </section>
      </div>
    </main>

    <!-- Quiet Footer -->
    <footer class="bg-[#FAF8F5] border-t border-[#E5E0D8] mt-auto py-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-[#5C5852]">
        <div>
          <span class="font-display font-semibold text-[#1A1917]">Coursepay</span> &middot; London After-School Enrichment Network
        </div>
        <div class="flex items-center gap-6">
          <button @click="goToCatalog" class="hover:text-[#1A1917] transition-colors cursor-pointer">Activities</button>
          <a href="#parent-reviews" @click="navigateToReviews" class="hover:text-[#1A1917] transition-colors">Reviews</a>
          <button @click="openContact" class="hover:text-[#1A1917] transition-colors cursor-pointer">Contact</button>
        </div>
      </div>
    </footer>

    <!-- Subtle Bottom-Right Toast Notification on Reservation -->
    <div
      v-if="lastAddedNotice && !showCart"
      class="fixed bottom-5 right-5 z-30 bg-[#1A1917] text-white px-4 py-3 rounded-xl shadow-lg flex items-center gap-4 max-w-sm border border-[#32302C]"
      role="status"
    >
      <div class="text-xs">
        <div class="font-semibold">Space reserved in bag</div>
        <div class="text-[#D8D1C5] truncate max-w-[190px]">{{ lastAddedNotice }}</div>
      </div>
      <button
        @click="showCart = true; lastAddedNotice = ''"
        class="px-3 py-1.5 text-xs font-semibold bg-[#1B4D3E] hover:bg-[#246652] text-white rounded-lg transition-colors whitespace-nowrap cursor-pointer"
      >
        View Bag ({{ cartTotalQuantity }})
      </button>
      <button
        @click="lastAddedNotice = ''"
        class="text-[#8E887F] hover:text-white cursor-pointer"
        aria-label="Dismiss notification"
      >
        <X class="w-4 h-4" />
      </button>
    </div>

    <!-- Class Detail Quick-View Modal -->
    <div
      v-if="selectedLesson"
      class="fixed inset-0 z-40 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4"
      @click.self="selectedLesson = null"
    >
      <div
        class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden border border-[#E5E0D8] shadow-2xl"
        role="dialog"
        aria-modal="true"
        :aria-label="selectedLesson.subject"
      >
        <div class="grid grid-cols-1 md:grid-cols-12">
          <div class="md:col-span-5 bg-[#EAE5DC] relative min-h-[220px]">
            <img
              :src="selectedLesson.image"
              :alt="selectedLesson.subject"
              referrerPolicy="no-referrer"
              class="w-full h-full object-cover"
              @error="handleImageError"
            />
          </div>

          <div class="md:col-span-7 p-6 space-y-5 flex flex-col justify-between">
            <div class="space-y-3">
              <div class="flex items-start justify-between gap-3">
                <p class="text-xs text-[#5C5852]">
                  {{ selectedLesson.category }} &middot; {{ selectedLesson.dayTime }}
                </p>
                <button
                  @click="selectedLesson = null"
                  class="text-[#5C5852] hover:text-[#1A1917] p-1 rounded-lg hover:bg-[#F2EFE9] cursor-pointer"
                  aria-label="Close details"
                >
                  <X class="w-4 h-4" />
                </button>
              </div>

              <h3 class="font-display text-2xl font-semibold text-[#1A1917] leading-tight">
                {{ selectedLesson.subject }}
              </h3>

              <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-xs text-[#5C5852]">
                <span class="inline-flex items-center gap-1.5 font-medium text-[#1A1917]">
                  <User class="w-3.5 h-3.5 text-[#1B4D3E]" />
                  <span>{{ selectedLesson.teacher }}</span>
                </span>
                <span class="inline-flex items-center gap-1">
                  <MapPin class="w-3.5 h-3.5 text-[#8E887F]" />
                  <span>{{ selectedLesson.location }} Campus</span>
                </span>
                <span class="inline-flex items-center gap-1 tabular-nums">
                  <Star class="w-3.5 h-3.5 text-amber-600 fill-amber-500" />
                  <span>{{ (selectedLesson.rating || 4.8).toFixed(1) }} ({{ selectedLesson.reviewsCount }} reviews)</span>
                </span>
              </div>

              <p class="text-sm text-[#5C5852] leading-relaxed pt-1">
                {{ selectedLesson.description }}
              </p>

              <div class="border-t border-[#F0ECE4] pt-3 space-y-1.5 text-xs text-[#5C5852]">
                <div class="flex items-center gap-2">
                  <ShieldCheck class="w-4 h-4 text-[#1B4D3E]" />
                  <span>Enhanced DBS-certified specialist &middot; All materials included</span>
                </div>
                <div class="flex items-center gap-2 tabular-nums">
                  <Clock class="w-4 h-4 text-[#1B4D3E]" />
                  <span>Strict 5-student cohort cap &middot; {{ selectedLesson.spaces }} spaces remaining</span>
                </div>
              </div>
            </div>

            <div class="border-t border-[#E5E0D8] pt-4 flex items-center justify-between gap-4">
              <div>
                <span class="text-xl font-bold text-[#1A1917] tabular-nums">&pound;{{ selectedLesson.price }}</span>
                <span class="text-xs text-[#5C5852]"> / session</span>
              </div>

              <div class="flex items-center gap-2">
                <button
                  v-if="getInCartQuantity(selectedLesson._id) > 0"
                  @click="showCart = true; selectedLesson = null"
                  class="px-3.5 py-2 text-xs font-semibold border border-[#D8D1C5] text-[#1A1917] rounded-lg hover:bg-[#F2EFE9] transition-colors cursor-pointer whitespace-nowrap"
                >
                  Open Bag ({{ getInCartQuantity(selectedLesson._id) }})
                </button>
                <button
                  @click="addToCart(selectedLesson)"
                  :disabled="selectedLesson.spaces <= 0"
                  :class="[
                    selectedLesson.spaces > 0
                      ? 'bg-[#1B4D3E] text-white hover:bg-[#143B2F] cursor-pointer'
                      : 'bg-[#F2EFE9] text-[#9A948C] cursor-not-allowed border border-[#E5E0D8]',
                    'px-4 py-2 text-xs font-semibold rounded-lg transition-colors whitespace-nowrap'
                  ]"
                >
                  {{ selectedLesson.spaces > 0 ? 'Reserve Space' : 'Cohort Full' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Slide-Over Enrolment Bag & Checkout Drawer -->
    <div
      v-if="showCart"
      class="fixed inset-0 z-40 bg-black/45 backdrop-blur-xs flex justify-end"
      @click.self="showCart = false"
    >
      <aside
        class="bg-[#FAF8F5] w-full max-w-lg h-full flex flex-col border-l border-[#E5E0D8] shadow-2xl overflow-hidden"
        role="dialog"
        aria-modal="true"
        aria-label="Enrolment Bag and Checkout"
      >
        <!-- Drawer Header -->
        <div class="px-6 py-4 bg-white border-b border-[#E5E0D8] flex items-center justify-between">
          <div>
            <h2 class="font-display text-xl font-semibold text-[#1A1917]">Enrolment Bag</h2>
            <p class="text-xs text-[#5C5852] tabular-nums">
              {{ cartTotalQuantity }} {{ cartTotalQuantity === 1 ? 'session' : 'sessions' }} selected
            </p>
          </div>
          <button
            @click="showCart = false"
            class="p-2 text-[#5C5852] hover:text-[#1A1917] rounded-lg hover:bg-[#F2EFE9] transition-colors cursor-pointer"
            aria-label="Close enrolment bag"
          >
            <X class="w-5 h-5" />
          </button>
        </div>

        <!-- Drawer Scrollable Body -->
        <div class="flex-1 overflow-y-auto p-6 space-y-6">
          <!-- Empty State -->
          <div v-if="cart.length === 0" class="py-16 text-center space-y-3 bg-white rounded-xl border border-[#E5E0D8] p-6">
            <ShoppingBag class="w-9 h-9 text-[#8E887F] mx-auto" />
            <h3 class="font-display text-lg font-semibold text-[#1A1917]">Your enrolment bag is empty</h3>
            <p class="text-xs text-[#5C5852] max-w-xs mx-auto leading-relaxed">
              Reserve spaces from our weekly activities catalog to complete enrolment for your child.
            </p>
            <button
              @click="showCart = false"
              class="mt-2 px-4 py-2 text-xs font-semibold bg-[#1B4D3E] text-white rounded-lg hover:bg-[#143B2F] transition-colors cursor-pointer"
            >
              Browse Classes
            </button>
          </div>

          <!-- Itemized Sessions & Stepper Controls -->
          <template v-else>
            <div class="bg-white rounded-xl border border-[#E5E0D8] divide-y divide-[#F0ECE4]">
              <div
                v-for="item in cart"
                :key="item.lesson._id"
                class="p-4 flex items-center justify-between gap-4"
              >
                <div class="flex items-center gap-3 min-w-0">
                  <img
                    :src="item.lesson.image"
                    :alt="item.lesson.subject"
                    referrerPolicy="no-referrer"
                    class="w-14 h-14 rounded-lg object-cover bg-[#EAE5DC] shrink-0 border border-[#E5E0D8]"
                    @error="handleImageError"
                  />
                  <div class="min-w-0">
                    <h4 class="text-sm font-semibold text-[#1A1917] truncate">
                      {{ item.lesson.subject }}
                    </h4>
                    <div class="text-xs text-[#5C5852] truncate mt-0.5">
                      {{ item.lesson.teacher }} &middot; {{ item.lesson.location }}
                    </div>
                    <div class="text-[11px] text-[#5C5852] mt-0.5 tabular-nums">
                      &pound;{{ item.lesson.price }} each &middot; {{ item.lesson.spaces }} left in cohort
                    </div>
                  </div>
                </div>

                <div class="flex flex-col items-end gap-1.5 shrink-0">
                  <span class="text-sm font-bold text-[#1A1917] tabular-nums">
                    &pound;{{ item.lesson.price * item.quantity }}
                  </span>
                  <div class="flex items-center border border-[#D8D1C5] rounded-lg bg-[#FAF8F5]">
                    <button
                      @click="removeFromCart(item.lesson._id)"
                      class="p-1.5 text-[#5C5852] hover:text-rose-700 transition-colors cursor-pointer"
                      title="Remove 1 space"
                      aria-label="Decrease quantity"
                    >
                      <Minus class="w-3.5 h-3.5" />
                    </button>
                    <span class="px-2 text-xs font-semibold tabular-nums text-[#1A1917]">
                      {{ item.quantity }}
                    </span>
                    <button
                      @click="addToCart(item.lesson)"
                      :disabled="item.lesson.spaces <= 0"
                      :class="[
                        item.lesson.spaces > 0
                          ? 'text-[#5C5852] hover:text-[#1B4D3E] cursor-pointer'
                          : 'text-[#C8C2B8] cursor-not-allowed',
                        'p-1.5 transition-colors'
                      ]"
                      title="Add 1 space"
                      aria-label="Increase quantity"
                    >
                      <Plus class="w-3.5 h-3.5" />
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Student & Parent Enrolment Form -->
            <form @submit.prevent="submitCheckout" class="bg-white p-5 rounded-xl border border-[#E5E0D8] space-y-4">
              <div>
                <h3 class="font-display text-lg font-semibold text-[#1A1917]">
                  Student &amp; Parent Details
                </h3>
                <p class="text-xs text-[#5C5852] mt-0.5">
                  Complete your contact details to confirm cohort placement.
                </p>
              </div>

              <!-- Full Name -->
              <div>
                <label for="checkout-name" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                  Student / Parent Full Name <span class="text-rose-700">*</span>
                </label>
                <div class="relative">
                  <input
                    id="checkout-name"
                    v-model="checkoutForm.name"
                    @input="touchField('name')"
                    type="text"
                    placeholder="e.g. Eleanor Vance"
                    class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                    :class="[
                      isNameValid
                        ? 'border-[#1B4D3E]'
                        : checkoutTouched.name && checkoutForm.name
                          ? 'border-rose-600'
                          : 'border-[#D8D1C5]'
                    ]"
                  />
                  <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
                    <CheckCircle2 v-if="isNameValid" class="w-4 h-4 text-[#1B4D3E]" />
                    <AlertCircle v-else-if="checkoutTouched.name && checkoutForm.name" class="w-4 h-4 text-rose-600" />
                  </div>
                </div>
                <p v-if="checkoutTouched.name && !isNameValid" class="text-[11px] text-rose-700 mt-1">
                  Name must contain letters and spaces only.
                </p>
                <p v-else class="text-[11px] text-[#5C5852] mt-1">
                  Letters and spaces only.
                </p>
              </div>

              <!-- Phone Number -->
              <div>
                <label for="checkout-phone" class="block text-xs font-semibold text-[#1A1917] mb-1.5">
                  Phone Number <span class="text-rose-700">*</span>
                </label>
                <div class="relative">
                  <input
                    id="checkout-phone"
                    v-model="checkoutForm.phone"
                    @input="touchField('phone')"
                    type="tel"
                    placeholder="e.g. 07911123456"
                    class="w-full px-3.5 py-2.5 text-sm bg-[#FAF8F5] focus:bg-white border rounded-lg focus:outline-none transition-colors"
                    :class="[
                      isPhoneValid
                        ? 'border-[#1B4D3E]'
                        : checkoutTouched.phone && checkoutForm.phone
                          ? 'border-rose-600'
                          : 'border-[#D8D1C5]'
                    ]"
                  />
                  <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
                    <CheckCircle2 v-if="isPhoneValid" class="w-4 h-4 text-[#1B4D3E]" />
                    <AlertCircle v-else-if="checkoutTouched.phone && checkoutForm.phone" class="w-4 h-4 text-rose-600" />
                  </div>
                </div>
                <p v-if="checkoutTouched.phone && !isPhoneValid" class="text-[11px] text-rose-700 mt-1">
                  Phone number must contain digits only (minimum 8 digits).
                </p>
                <p v-else class="text-[11px] text-[#5C5852] mt-1">
                  Digits only, minimum 8 digits.
                </p>
              </div>

              <!-- Order Summary -->
              <div class="p-4 bg-[#FAF8F5] rounded-lg border border-[#E5E0D8] space-y-2 text-xs">
                <div class="flex items-center justify-between text-[#5C5852]">
                  <span>Reserved Sessions</span>
                  <span class="font-semibold text-[#1A1917] tabular-nums">{{ cartTotalQuantity }}</span>
                </div>
                <div class="flex items-center justify-between text-[#5C5852]">
                  <span>Registration Fee</span>
                  <span class="font-semibold text-[#1B4D3E]">&pound;0.00 (Waived)</span>
                </div>
                <div class="border-t border-[#E5E0D8] pt-2 flex items-center justify-between font-bold text-sm text-[#1A1917]">
                  <span>Total Payable</span>
                  <span class="tabular-nums">&pound;{{ cartTotalPrice }}</span>
                </div>
              </div>

              <div v-if="checkoutError" class="p-3 bg-rose-50 border border-rose-200 text-rose-800 rounded-lg text-xs flex items-center gap-2">
                <AlertCircle class="w-4 h-4 shrink-0 text-rose-700" />
                <span>{{ checkoutError }}</span>
              </div>

              <button
                type="submit"
                :disabled="!canCheckout || submittingOrder"
                :class="[
                  canCheckout && !submittingOrder
                    ? 'bg-[#1B4D3E] text-white hover:bg-[#143B2F] cursor-pointer'
                    : 'bg-[#F2EFE9] text-[#9A948C] cursor-not-allowed border border-[#E5E0D8]',
                  'w-full py-3 px-4 text-sm font-semibold rounded-lg transition-colors flex items-center justify-center gap-2'
                ]"
              >
                <Check v-if="canCheckout && !submittingOrder" class="w-4 h-4" />
                <div v-if="submittingOrder" class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></div>
                <span>
                  {{ submittingOrder ? 'Confirming Enrolment...' : `Confirm Booking · £${cartTotalPrice}` }}
                </span>
              </button>
            </form>
          </template>
        </div>
      </aside>
    </div>

    <!-- Order Confirmation Receipt Modal -->
    <div
      v-if="orderConfirmation"
      class="fixed inset-0 z-50 bg-black/55 backdrop-blur-xs flex items-center justify-center p-4"
    >
      <div
        class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-7 shadow-2xl border border-[#E5E0D8] space-y-5"
        role="dialog"
        aria-modal="true"
        aria-label="Booking Confirmed"
      >
        <div class="text-center space-y-2">
          <div class="w-12 h-12 bg-[#EEF5F2] text-[#1B4D3E] rounded-full flex items-center justify-center mx-auto">
            <Check class="w-6 h-6 stroke-3" />
          </div>
          <h3 class="font-display text-2xl font-semibold tracking-tight text-[#1A1917]">Enrolment Confirmed</h3>
          <p class="text-xs text-[#5C5852]">
            Your spaces are reserved and your booking receipt is ready.
          </p>
        </div>

        <div class="p-4 bg-[#FAF8F5] rounded-xl border border-[#E5E0D8] space-y-3 text-xs">
          <div class="flex items-center justify-between pb-2 border-b border-[#E5E0D8]">
            <span class="text-[#5C5852]">Order Reference</span>
            <span class="font-mono text-[#1A1917] font-semibold truncate max-w-[200px]">
              {{ orderConfirmation.orderId }}
            </span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-[#5C5852]">Student / Parent</span>
            <span class="font-semibold text-[#1A1917]">{{ orderConfirmation.order.name }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-[#5C5852]">Telephone</span>
            <span class="font-semibold text-[#1A1917] font-mono">{{ orderConfirmation.order.phone }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-[#5C5852]">Total Paid</span>
            <span class="font-bold text-[#1A1917] text-sm tabular-nums">&pound;{{ orderConfirmation.order.totalPrice }}</span>
          </div>
          <div class="pt-2 border-t border-[#E5E0D8]">
            <span class="text-[#5C5852] block mb-1.5">Booked Sessions</span>
            <ul class="space-y-1">
              <li
                v-for="(item, idx) in orderConfirmation.order.items"
                :key="idx"
                class="flex items-center justify-between text-[#1A1917]"
              >
                <span class="truncate pr-2">&bull; {{ item.subject }} ({{ item.location }})</span>
                <span class="font-semibold tabular-nums shrink-0">&pound;{{ item.price * item.quantity }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="space-y-2.5 pt-1">
          <button
            @click="downloadReceipt"
            class="w-full py-2.5 px-4 text-xs font-semibold bg-[#1B4D3E] text-white rounded-lg hover:bg-[#143B2F] transition-colors cursor-pointer flex items-center justify-center gap-2"
          >
            <Download class="w-4 h-4" />
            <span>Download Official Receipt (.txt)</span>
          </button>
          <button
            @click="orderConfirmation = null; showCart = false"
            class="w-full py-2.5 px-4 text-xs font-semibold bg-[#F2EFE9] text-[#1A1917] rounded-lg hover:bg-[#E5E0D8] transition-colors cursor-pointer flex items-center justify-center"
          >
            Return to Catalog
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import {
  ShoppingBag,
  Search,
  ArrowUp,
  ArrowDown,
  ArrowLeft,
  MapPin,
  Check,
  X,
  Plus,
  Minus,
  Download,
  SlidersHorizontal,
  Clock,
  Star,
  BookOpen,
  ShieldCheck,
  CheckCircle2,
  AlertCircle,
  Mail,
  Phone,
  Send,
  User
} from 'lucide-vue-next';
import heroCampusImg from './assets/images/hero_campus_studio_1796634442937.jpg';

interface Lesson {
  _id: string;
  subject: string;
  location: string;
  teacher: string;
  price: number;
  spaces: number;
  initialSpaces: number;
  image: string;
  rating: number;
  reviewsCount: number;
  category: string;
  dayTime: string;
  description: string;
}

interface CartItem {
  lesson: Lesson;
  quantity: number;
}

interface OrderConfirmation {
  orderId: string;
  order: {
    name: string;
    phone: string;
    totalPrice: number;
    items: {
      subject: string;
      location: string;
      price: number;
      quantity: number;
    }[];
  };
}

// Reactive State
const lessons = ref<Lesson[]>([]);
const filteredLessons = ref<Lesson[]>([]);
const cart = ref<CartItem[]>([]);
const showCart = ref(false);
const showContact = ref(false);
const selectedLesson = ref<Lesson | null>(null);
const lastAddedNotice = ref('');
const loading = ref(true);
const submittingOrder = ref(false);
const orderConfirmation = ref<OrderConfirmation | null>(null);
const checkoutError = ref('');

// Search & Filter State
const searchQuery = ref('');
const selectedCategory = ref('All');
const selectedLocation = ref('All');
const categoryFilters = ['All', 'STEM', 'Tech', 'Creative', 'Strategy', 'Athletics', 'Music'];
const locationFilters = [
  'All',
  'Hendon',
  'Camden',
  'Westminster',
  'Greenwich',
  'Kensington',
  'Islington',
  'Chelsea',
  'Richmond',
  'Stratford',
  'Hampstead'
];

// Sorting State
const sortKey = ref<'subject' | 'location' | 'teacher' | 'price' | 'spaces'>('subject');
const sortOrder = ref<'asc' | 'desc'>('asc');

const sortAttributes = [
  { key: 'subject' as const, label: 'Subject' },
  { key: 'teacher' as const, label: 'Teacher' },
  { key: 'location' as const, label: 'Location' },
  { key: 'price' as const, label: 'Price' },
  { key: 'spaces' as const, label: 'Availability' }
];

// Checkout Form State
const checkoutForm = ref({
  name: '',
  phone: ''
});

const checkoutTouched = ref({
  name: false,
  phone: false
});

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  subject: 'Enrolment Assistance',
  message: ''
});

const contactTouched = ref({
  name: false,
  email: false,
  phone: false,
  message: false
});

const contactSending = ref(false);
const contactSuccess = ref<{ inquiryId: string; message: string } | null>(null);
const contactError = ref('');

// Regex Validators
const isNameValid = computed(() => {
  const trimmed = checkoutForm.value.name.trim();
  return trimmed.length >= 2 && /^[a-zA-Z\s]+$/.test(trimmed);
});

const isPhoneValid = computed(() => {
  const trimmed = checkoutForm.value.phone.trim();
  return trimmed.length >= 8 && /^[0-9]+$/.test(trimmed);
});

const isContactNameValid = computed(() => {
  const trimmed = contactForm.value.name.trim();
  return trimmed.length >= 2 && /^[a-zA-Z\s]+$/.test(trimmed);
});

const isContactEmailValid = computed(() => {
  const trimmed = contactForm.value.email.trim();
  return trimmed.length > 3 && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(trimmed);
});

const isContactPhoneValid = computed(() => {
  const trimmed = contactForm.value.phone.trim();
  if (!trimmed) return true;
  return trimmed.length >= 8 && /^[0-9]+$/.test(trimmed);
});

const isContactMessageValid = computed(() => {
  return contactForm.value.message.trim().length >= 10;
});

const canSubmitContact = computed(() => {
  return (
    isContactNameValid.value &&
    isContactEmailValid.value &&
    isContactPhoneValid.value &&
    isContactMessageValid.value
  );
});

const canCheckout = computed(() => {
  return cart.value.length > 0 && isNameValid.value && isPhoneValid.value;
});

// Cart Totals
const cartTotalQuantity = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.quantity, 0);
});

const cartTotalPrice = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.lesson.price * item.quantity, 0);
});

const hasActiveFilters = computed(() => {
  return (
    searchQuery.value.trim().length > 0 ||
    selectedCategory.value !== 'All' ||
    selectedLocation.value !== 'All'
  );
});

function getInCartQuantity(lessonId: string): number {
  const item = cart.value.find(c => c.lesson._id === lessonId);
  return item ? item.quantity : 0;
}

function getCategoryCount(category: string): number {
  if (category === 'All') return lessons.value.length;
  return lessons.value.filter(l => l.category === category).length;
}

// Universal origin-aware API fetch helper
function getApiUrl(endpoint: string): string {
  if (typeof window !== 'undefined' && window.location && window.location.origin) {
    return `${window.location.origin}${endpoint}`;
  }
  return endpoint;
}

// Fetch lessons from Express / MongoDB backend
async function fetchLessons() {
  loading.value = true;
  try {
    const res = await fetch(getApiUrl('/api/lessons'));
    if (!res.ok) throw new Error('Failed to fetch lessons');
    const data = await res.json();
    lessons.value = data;
    filterLessons();
  } catch (err) {
    console.error('Error fetching lessons:', err);
  } finally {
    loading.value = false;
  }
}

// Search debounce timer
let searchTimeout: ReturnType<typeof setTimeout> | null = null;
function handleSearchInput() {
  if (searchTimeout) clearTimeout(searchTimeout);
  filterLessons();
  searchTimeout = setTimeout(async () => {
    if (searchQuery.value.trim()) {
      try {
        const res = await fetch(
          getApiUrl(`/api/lessons/search?q=${encodeURIComponent(searchQuery.value.trim())}`)
        );
        if (res.ok) {
          const results = await res.json();
          applySpacesFromCatalog(results);
          filterLessons();
        }
      } catch (e) {
        console.error('Search API error:', e);
      }
    }
  }, 250);
}

// Filter lessons based on search query, category, and location
function filterLessons() {
  const query = searchQuery.value.trim().toLowerCase();
  filteredLessons.value = lessons.value.filter(lesson => {
    const matchesCategory =
      selectedCategory.value === 'All' ||
      lesson.category.toLowerCase() === selectedCategory.value.toLowerCase();
    const matchesLocation =
      selectedLocation.value === 'All' ||
      lesson.location.toLowerCase() === selectedLocation.value.toLowerCase();
    const matchesSearch =
      !query ||
      lesson.subject.toLowerCase().includes(query) ||
      lesson.location.toLowerCase().includes(query) ||
      (lesson.teacher || '').toLowerCase().includes(query) ||
      lesson.category.toLowerCase().includes(query) ||
      lesson.description.toLowerCase().includes(query) ||
      lesson.price.toString().includes(query);

    return matchesCategory && matchesLocation && matchesSearch;
  });
}

function clearSearch() {
  searchQuery.value = '';
  filterLessons();
}

function resetAllFilters() {
  searchQuery.value = '';
  selectedCategory.value = 'All';
  selectedLocation.value = 'All';
  filterLessons();
}

function applySpacesFromCatalog(sourceArray: Lesson[]) {
  sourceArray.forEach(remote => {
    const local = lessons.value.find(l => l._id === remote._id);
    if (local) {
      remote.spaces = local.spaces;
    }
  });
}

// Sorted and filtered lessons list
const filteredAndSortedLessons = computed(() => {
  const items = [...filteredLessons.value];
  const order = sortOrder.value === 'asc' ? 1 : -1;

  return items.sort((a, b) => {
    if (sortKey.value === 'price') {
      return (a.price - b.price) * order;
    }
    if (sortKey.value === 'spaces') {
      return (a.spaces - b.spaces) * order;
    }
    if (sortKey.value === 'subject') {
      return a.subject.localeCompare(b.subject) * order;
    }
    if (sortKey.value === 'location') {
      return a.location.localeCompare(b.location) * order;
    }
    if (sortKey.value === 'teacher') {
      return (a.teacher || '').localeCompare(b.teacher || '') * order;
    }
    return 0;
  });
});

let noticeTimeout: ReturnType<typeof setTimeout> | null = null;
function addToCart(lesson: Lesson) {
  if (lesson.spaces <= 0) return;

  lesson.spaces -= 1;

  const existingIndex = cart.value.findIndex(item => item.lesson._id === lesson._id);
  if (existingIndex > -1) {
    cart.value[existingIndex].quantity += 1;
  } else {
    cart.value.push({
      lesson,
      quantity: 1
    });
  }

  lastAddedNotice.value = `${lesson.subject} (${lesson.location})`;
  if (noticeTimeout) clearTimeout(noticeTimeout);
  noticeTimeout = setTimeout(() => {
    lastAddedNotice.value = '';
  }, 4500);
}

function removeFromCart(lessonId: string) {
  const itemIndex = cart.value.findIndex(item => item.lesson._id === lessonId);
  if (itemIndex === -1) return;

  const item = cart.value[itemIndex];
  const lesson = lessons.value.find(l => l._id === lessonId);
  if (lesson) {
    lesson.spaces += 1;
  }

  if (item.quantity > 1) {
    item.quantity -= 1;
  } else {
    cart.value.splice(itemIndex, 1);
  }
}

function goToCatalog() {
  showContact.value = false;
  showCart.value = false;
  selectedLesson.value = null;
  if (typeof window !== 'undefined') {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
}

function navigateToReviews() {
  showContact.value = false;
  showCart.value = false;
  selectedLesson.value = null;
}

function openContact() {
  showContact.value = true;
  showCart.value = false;
  selectedLesson.value = null;
  if (typeof window !== 'undefined') {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
}

function touchField(field: 'name' | 'phone') {
  checkoutTouched.value[field] = true;
}

// Submit Checkout Order (POST /api/orders and PUT /api/lessons/:id)
async function submitCheckout() {
  if (!canCheckout.value || submittingOrder.value) return;

  submittingOrder.value = true;
  checkoutError.value = '';
  try {
    const lessonIDs: string[] = [];
    const items = cart.value.map(c => {
      for (let i = 0; i < c.quantity; i++) {
        lessonIDs.push(c.lesson._id);
      }
      return {
        lessonId: c.lesson._id,
        subject: c.lesson.subject,
        location: c.lesson.location,
        price: c.lesson.price,
        quantity: c.quantity
      };
    });

    const orderPayload = {
      name: checkoutForm.value.name.trim(),
      phone: checkoutForm.value.phone.trim(),
      lessonIDs,
      items,
      totalPrice: cartTotalPrice.value
    };

    const orderRes = await fetch(getApiUrl('/api/orders'), {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(orderPayload)
    });

    if (!orderRes.ok) {
      const err = await orderRes.json();
      throw new Error(err.error || 'Failed to place order');
    }

    const orderData = await orderRes.json();

    for (const item of cart.value) {
      await fetch(getApiUrl(`/api/lessons/${item.lesson._id}`), {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ spaces: item.lesson.spaces })
      });
    }

    orderConfirmation.value = orderData;
    cart.value = [];
    checkoutForm.value = { name: '', phone: '' };
    checkoutTouched.value = { name: false, phone: false };
    showCart.value = false;
  } catch (err: any) {
    checkoutError.value = err.message || 'Failed to place order. Please try again.';
  } finally {
    submittingOrder.value = false;
  }
}

function downloadReceipt() {
  if (!orderConfirmation.value) return;

  const order = orderConfirmation.value.order;
  const orderId = orderConfirmation.value.orderId;
  const dateStr = new Date().toLocaleString('en-GB', {
    dateStyle: 'full',
    timeStyle: 'short'
  });

  const itemsList = order.items
    .map(
      item =>
        `  * ${item.subject.padEnd(28, ' ')} | Location: ${item.location.padEnd(12, ' ')} | Qty: ${item.quantity} | Amount: £${item.price * item.quantity}`
    )
    .join('\n');

  const receiptContent = `======================================================================
                     EDUCLUB AFTER-SCHOOL NETWORK
                       OFFICIAL BOOKING RECEIPT
======================================================================

Order Reference ID:  ${orderId}
Booking Timestamp:   ${dateStr}

CUSTOMER INFORMATION
----------------------------------------------------------------------
Student / Parent:    ${order.name}
Contact Telephone:   ${order.phone}

BOOKED LESSONS & SESSIONS
----------------------------------------------------------------------
${itemsList}

SUMMARY
----------------------------------------------------------------------
Total Enrolled Sessions: ${order.items.reduce((acc, it) => acc + it.quantity, 0)}
Registration Fee:        £0.00 (Waived)
Total Paid:              £${order.totalPrice}
Payment Status:          PAID & CONFIRMED
Registry Status:         Reserved in MongoDB Database

IMPORTANT INFORMATION
----------------------------------------------------------------------
- Please present this confirmation receipt at the first session.
- Class cohorts are strictly limited to 5 students.
- Instructors are DBS certified and verify attendance at the venue.
- For queries or adjustments, contact: enrolments@educlub.ac.uk

======================================================================
              Thank you for learning with Coursepay!
======================================================================
`;

  const blob = new Blob([receiptContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = `Coursepay-Receipt-${orderId.slice(-8).toUpperCase()}.txt`;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
}

function handleImageError(event: Event) {
  const img = event.target as HTMLImageElement;
  img.src =
    "data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org/2000/svg%22%20width%3D%22400%22%20height%3D%22300%22%20viewBox%3D%220%200%20400%20300%22%3E%3Crect%20fill%3D%22%23EAE5DC%22%20width%3D%22400%22%20height%3D%22300%22%2F%3E%3Ctext%20fill%3D%22%235C5852%22%20font-family%3D%22Georgia,serif%22%20font-size%3D%2218%22%20x%3D%2250%25%22%20y%3D%2250%25%22%20text-anchor%3D%22middle%22%20dominant-baseline%3D%22middle%22%3ECoursepay%20Activity%3C%2Ftext%3E%3C%2Fsvg%3E";
}

function scrollToActivities() {
  const el = document.getElementById('activities-section');
  if (el) el.scrollIntoView({ behavior: 'smooth' });
}

function touchContactField(field: 'name' | 'email' | 'phone' | 'message') {
  contactTouched.value[field] = true;
}

async function submitContact() {
  if (!canSubmitContact.value || contactSending.value) return;

  contactSending.value = true;
  contactError.value = '';

  try {
    const res = await fetch(getApiUrl('/api/contact'), {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name: contactForm.value.name.trim(),
        email: contactForm.value.email.trim(),
        phone: contactForm.value.phone.trim(),
        subject: contactForm.value.subject,
        message: contactForm.value.message.trim()
      })
    });

    const data = await res.json();
    if (!res.ok) {
      throw new Error(data.error || 'Failed to submit your message.');
    }

    contactSuccess.value = {
      inquiryId: data.inquiryId || `INQ-${Date.now().toString(36).toUpperCase()}`,
      message:
        data.message ||
        'Thank you for reaching out! Your message has been received and our team will get back to you shortly.'
    };

    contactForm.value = {
      name: '',
      email: '',
      phone: '',
      subject: 'Enrolment Assistance',
      message: ''
    };
    contactTouched.value = {
      name: false,
      email: false,
      phone: false,
      message: false
    };
  } catch (err: any) {
    contactError.value = err.message || 'Unable to connect to the server. Please try again.';
  } finally {
    contactSending.value = false;
  }
}

function handleEscape(e: KeyboardEvent) {
  if (e.key === 'Escape') {
    if (orderConfirmation.value) {
      orderConfirmation.value = null;
    } else if (selectedLesson.value) {
      selectedLesson.value = null;
    } else if (showCart.value) {
      showCart.value = false;
    }
  }
}

onMounted(() => {
  fetchLessons();
  window.addEventListener('keydown', handleEscape);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleEscape);
});
</script>
