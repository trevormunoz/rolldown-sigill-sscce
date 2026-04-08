<script>
  import { Maybe } from 'purify-ts';
  let { label = 'Click me' } = $props();
  const wrapped = Maybe.of(label);
</script>
<button>{wrapped.orDefault('fallback')}</button>
