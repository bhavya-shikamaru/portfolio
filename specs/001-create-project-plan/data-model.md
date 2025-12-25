# Data Model

This document defines the data structures for the portfolio website.

## `HeroData`

-   **greeting**: `string` - The greeting text (e.g., "Hi, I'm").
-   **name**: `string` - The name of the person.
-   **roles**: `string[]` - A list of roles to be displayed in the typing effect.
-   **tagline**: `string` - The professional tagline.
-   **ctaButtons**: `object`
    -   **primary**: `object`
        -   **text**: `string`
        -   **action**: `string` (URL or section ID)
    -   **secondary**: `object`
        -   **text**: `string`
        -   **action**: `string` (URL or section ID)
-   **socialLinks**: `object[]`
    -   **platform**: `string` (e.g., "GitHub", "LinkedIn")
    -   **url**: `string`
    -   **icon**: `string` (e.g., "FaGithub")

## `AboutData`

-   **name**: `string`
-   **title**: `string`
-   **bio**: `string[]` - Paragraphs of the biography.
-   **image**: `string` - URL to the profile picture.
-   **techStack**: `string[]` - List of technologies.
-   **stats**: `object`
    -   **projects**: `number`
    -   **technologies**: `number`
    -   **achievements**: `number`
    -   **problemsSolved**: `number`

## `Skill`

-   **id**: `string`
-   **name**: `string`
-   **category**: `'language' | 'frontend' | 'backend' | 'tool'`
-   **icon**: `string` - React Icons component name or SVG.
-   **proficiency**: `'beginner' | 'intermediate' | 'advanced'`
-   **yearsOfExperience**: `number` (optional)

## `Project`

-   **id**: `string`
-   **title**: `string`
-   **description**: `string`
-   **longDescription**: `string`
-   **technologies**: `string[]`
-   **features**: `string[]`
-   **image**: `string` - URL to the project image.
-   **liveUrl**: `string` (optional)
-   **githubUrl**: `string`
-   **featured**: `boolean`
-   **category**: `'frontend' | 'fullstack' | 'backend' | 'tool'`
-   **completionDate**: `string` (YYYY-MM-DD)

## `TimelineEntry`

-   **id**: `string`
-   **type**: `'work' | 'education' | 'achievement'`
-   **title**: `string`
-   **organization**: `string`
-   **duration**: `string` (e.g., "June 2024 - August 2024")
-   **logo**: `string` (optional) - URL to a logo.
-   **description**: `string`
-   **achievements**: `string[]`
-   **skills**: `string[]` (optional)
-   **link**: `string` (optional)

## `BlogPost`

-   **id**: `string`
-   **title**: `string`
-   **excerpt**: `string`
-   **content**: `string` (optional) - Full markdown content.
-   **coverImage**: `string` - URL to the cover image.
-   **category**: `'react' | 'nodejs' | 'dsa' | 'career' | 'tutorial'`
-   **readTime**: `number` (in minutes)
-   **publishDate**: `string` (YYYY-MM-DD)
-   **slug**: `string`
-   **tags**: `string[]`
