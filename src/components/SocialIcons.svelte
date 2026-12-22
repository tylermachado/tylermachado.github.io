<script lang="ts">

	import Fa6BrandsSquareBehance from '~icons/fa6-brands/square-behance';
	import Fa6BrandsLinkedin from '~icons/fa6-brands/linkedin';
	import Fa6BrandsSquareGithub from '~icons/fa6-brands/square-github';
	import Fa6BrandsSquareBluesky from '~icons/fa6-brands/square-bluesky';

  let { 
        lightIcons = true,
        className = '',
        size = 6
    } = $props<{
        lightIcons?: boolean,
        className?: string,
        size?: number
    }>();

  let iconColor = lightIcons 
    ? 'text-[var(--color-base-white)] hover:text-gray-300 dark:text-gray-500' 
    : 'text-[var(--color-base-black)] hover:text-gray-700 dark:text-gray-400';

  let sizeClasses = `w-${size} h-${size}`
  let iconClasses = `${sizeClasses} ${iconColor}`;
  </script>

<div class={`flex gap-2 ${className}`}>
  <a href='https://www.linkedin.com/in/tylermachado/' aria-label='LinkedIn' target='_blank' rel='noopener noreferrer'>
    <Fa6BrandsLinkedin class={iconClasses} aria-hidden="true" />
  </a>
  <a href='//github.com/tylermachado' aria-label='GitHub' target='_blank' rel='noopener noreferrer'>
    <Fa6BrandsSquareGithub class={iconClasses} aria-hidden="true" />
  </a>
  <a href='https://www.behance.net/tymastudio' aria-label='Behance' target='_blank' rel='noopener noreferrer'>
    <Fa6BrandsSquareBehance class={iconClasses} aria-hidden="true" />
  </a>
  <a href='https://bsky.app/profile/tylermachado.com' aria-label='Bluesky' target='_blank' rel='noopener noreferrer'>
    <Fa6BrandsSquareBluesky class={iconClasses} aria-hidden="true" />
  </a>
</div>