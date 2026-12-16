<script setup lang="ts">
import { destinations, posts, site } from '#shared/data'

const { absolute } = useSiteUrl()

const faqItems = [
  {
    q: 'What is the main philosophy behind slow travel?',
    a: 'Slow travel prioritizes connection over sight-seeing by spending longer periods in fewer places to experience authentic local life, culture, and food.',
  },
  {
    q: 'How are the destination guides compiled?',
    a: 'Guides are written based on first-hand experiences, featuring verified costs, real transit schedules, and practical advice for independent travelers.',
  },
  {
    q: 'Which regions are covered in the slow travel guides?',
    a: 'Content focuses primarily on accessible slow travel destinations across Europe, Southeast Asia, and Latin America.',
  },
  {
    q: 'Are the itineraries suitable for budget travelers?',
    a: 'Yes, itineraries include options for various budgets, emphasizing cost-effective local transport, homestays, and regional dining.',
  },
]

usePageSeo({
  title: 'Slow Travel Stories and Destination Guides | Wanderlust',
  description:
    'Wanderlust is an independent travel blog with in-depth destination guides, honest packing advice and slow travel stories from around the world.',
  path: '/',
})

const latestPosts = [...posts].sort((a, b) => b.datePublished.localeCompare(a.datePublished)).slice(0, 2)

const orgId = `${absolute('/')}#organization`
const siteId = `${absolute('/')}#website`
const pageId = `${absolute('/')}#webpage`

// One connected graph: every node links to the others through @id.
useJsonLd({
  '@context': 'https://schema.org',
  '@graph': [
    {
      '@type': 'Organization',
      '@id': orgId,
      'name': site.name,
      'url': absolute('/'),
      'logo': absolute('/images/logo.svg'),
      'email': site.email,
      'founder': site.founders.map(name => ({ '@type': 'Person', name })),
    },
    {
      '@type': 'WebSite',
      '@id': siteId,
      'name': site.name,
      'url': absolute('/'),
      'description': site.tagline,
      'publisher': { '@id': orgId },
    },
    {
      '@type': 'WebPage',
      '@id': pageId,
      'name': 'Slow Travel Stories and Destination Guides | Wanderlust',
      'description':
        'Wanderlust is an independent travel blog with in-depth destination guides, honest packing advice and slow travel stories from around the world.',
      'url': absolute('/'),
      'isPartOf': { '@id': siteId },
      'publisher': { '@id': orgId },
      'breadcrumb': { '@id': `${pageId}-breadcrumb` },
      'mainEntity': { '@id': `${pageId}-faq` },
    },
    {
      ...breadcrumbLd([{ name: 'Home', path: '' }], absolute),
      '@context': undefined,
      '@id': `${pageId}-breadcrumb`,
    },
    {
      '@type': 'FAQPage',
      '@id': `${pageId}-faq`,
      'mainEntity': faqItems.map(f => ({
        '@type': 'Question',
        'name': f.q,
        'acceptedAnswer': { '@type': 'Answer', 'text': f.a },
      })),
    },
    ...latestPosts.map(p => ({
      '@type': 'BlogPosting',
      'headline': p.headline,
      'description': p.excerpt,
      'url': absolute(`/blog/${p.slug}`),
      'image': absolute(p.image),
      'datePublished': p.datePublished,
      'dateModified': p.datePublished,
      'author': { '@type': 'Person', 'name': p.author },
      'publisher': { '@id': orgId },
      'isPartOf': { '@id': siteId },
    })),
  ],
})
</script>

<template>
  <div>
    <section class="hero">
      <div>
        <h1>Slow travel stories and honest destination guides</h1>
        <p class="lead">
          We are Maya and Tom, two former office workers who swapped commutes for train timetables. Wanderlust is
          where we share the places that changed us and the practical advice we wish we had before we left.
        </p>
        <p><NuxtLink class="button" to="/destinations">Explore our destination guides</NuxtLink></p>
      </div>
      <img
        src="/images/hero-mountains.svg"
        alt="Hiking trail winding towards snow-capped mountains at sunrise"
        width="1200"
        height="675"
      >
    </section>

    <section>
      <h2>Featured destinations</h2>
      <p>
        Every guide on Wanderlust is based on at least two weeks on the ground. We walk the neighbourhoods, eat where
        locals eat and ride the buses, so our advice reflects how a place really feels rather than how it looks in a
        brochure. Start with one of our most-read guides below.
      </p>
      <div class="grid">
        <article v-for="d in destinations" :key="d.slug" class="card">
          <img :src="d.image" :alt="d.imageAlt" width="800" height="450">
          <h3>{{ d.name }}, {{ d.country }}</h3>
          <p>{{ d.summary }}</p>
          <NuxtLink :to="`/destinations/${d.slug}`">Read the {{ d.name }} travel guide</NuxtLink>
        </article>
      </div>
    </section>

    <section>
      <h2>Latest from the blog</h2>
      <p>
        Between longer guides we write shorter pieces on packing, budgeting, rail passes and staying healthy on the
        road. These are the two most recent.
      </p>
      <ul>
        <li v-for="p in latestPosts" :key="p.slug">
          <NuxtLink :to="`/blog/${p.slug}`">{{ p.headline }}</NuxtLink> &mdash; {{ p.excerpt }}
        </li>
      </ul>
    </section>

    <section>
      <h2>Why slow travel?</h2>
      <p>
        Staying longer in fewer places is cheaper, kinder to the communities you visit and far more rewarding. You get
        to know the baker on the corner, find the café that is not in any guidebook and come home rested instead of
        exhausted. Read more <NuxtLink to="/about">about our story</NuxtLink> or send us a question through the
        <NuxtLink to="/contact">contact page</NuxtLink>. For a wider view of the idea, see the
        <a href="https://en.wikipedia.org/wiki/Slow_travel" rel="noopener">Wikipedia article on slow travel</a>.
      </p>
    </section>

    <section>
      <h2>Embracing the Art of Slow Travel</h2>
      <p>
        Slow travel is more than just a way to see the world; it is a mindset that prioritizes deep connections over
        rushed itineraries. Instead of ticking off crowded tourist hotspots in a few days, slow travelers choose to
        linger in quiet neighborhoods, shop at local morning markets, and share long conversations over coffee. By
        taking your time, you unpack the true essence of a culture and build lasting memories that go far beyond a
        simple postcard view.
      </p>
      <p>
        Our honest destination guides highlight authentic experiences designed to help you tread lightly and
        meaningfully. From spending a week in a rural Italian village learning traditional pasta making to navigating
        Japan's scenic countryside by train, we provide practical tips for immersive journeys. You will discover
        actionable advice on finding eco-friendly accommodations, supporting family-owned businesses, and choosing
        low-carbon transportation options that make your adventures both rewarding and responsible.
      </p>
      <p>
        When you slow down, the unexpected moments often become the highlights of your trip. Whether it is stumbling
        upon a hidden alleyway bookstore in Lisbon or watching the sunset alongside locals in a coastal fishing
        village, taking a measured approach transforms travel from exhausting to restorative. Explore our curated
        personal stories and detailed region guides to inspire your next mindful getaway.
      </p>
    </section>

    <section>
      <h2>Key Information</h2>
      <ul>
        <li>Slow travel focuses on immersive, long-term experiences that support local economies and reduce environmental impact.</li>
        <li>Honest destination guides provide unfiltered itineraries, true travel costs, and practical logistics for independent travelers.</li>
        <li>Destination coverage includes detailed region-by-region guides across Europe, Southeast Asia, and Latin America.</li>
        <li>Cultural guides offer actionable advice on navigating public transit, respecting local customs, and finding authentic regional cuisine.</li>
      </ul>
    </section>

    <section>
      <h2>Frequently Asked Questions</h2>
      <template v-for="f in faqItems" :key="f.q">
        <h3>{{ f.q }}</h3>
        <p>{{ f.a }}</p>
      </template>
    </section>
  </div>
</template>
