<script setup lang="ts">
import { address, site } from '#shared/site'

/*
 * Terms for vouchers. The wording is the studio's own text; "soweit gesetzlich zulässig" stays in
 * because blanket exclusions are not effective against consumers otherwise — have it reviewed
 * legally before the first voucher is sold.
 */
usePage({
  title: 'Gutscheinbedingungen',
  description: `Bedingungen für Gutscheine von ${site.name}, ${address.city}.`,
  ogLabel: 'Rechtliches',
})

// Like /impressum: not for the search index, but it has to stay reachable and linked.
useHead({ meta: [{ name: 'robots', content: 'noindex, follow' }] })

const terms = [
  'Der Gutschein kann ausschließlich für die vom ausstellenden Unternehmen angebotenen und entsprechend freigegebenen Waren und Dienstleistungen eingelöst werden.',
  'Eine Barauszahlung des Gutscheinwertes sowie eines eventuellen Restguthabens ist grundsätzlich ausgeschlossen, soweit gesetzlich zulässig.',
  'Eine Teileinlösung des Gutscheins ist möglich. Ein verbleibendes Guthaben wird dokumentiert.',
  'Der Gutschein ist übertragbar, sofern er nicht ausdrücklich als persönlicher Gutschein ausgestellt wurde.',
  'Der Gutschein ist sorgfältig aufzubewahren. Bei Verlust, Diebstahl oder unbefugter Verwendung besteht grundsätzlich kein Anspruch auf Ersatz, soweit gesetzlich zulässig.',
  'Eine doppelte Einlösung oder Vervielfältigung des Gutscheins ist ausgeschlossen.',
  'Für vereinbarte Termine gelten die jeweils mitgeteilten Termin- und Stornierungsbedingungen.',
  'Es gelten die gesetzlichen Verjährungsfristen, sofern keine wirksame abweichende Vereinbarung getroffen wurde.',
  'Gesetzliche Ansprüche des Kunden bleiben unberührt.',
]
</script>

<template>
  <article>
    <SfSeitenkopf title="Gutscheinbedingungen" label="Rechtliches" />

    <div class="sf-container">
      <div class="sf-prose">
        <ol>
          <li v-for="term in terms" :key="term">{{ term }}</li>
        </ol>
      </div>
    </div>
  </article>
</template>
