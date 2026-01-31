# Design Doc: Universal Content Generation System

> Please DON'T remove notes for AI

## Requirements

> Notes for AI: Keep it simple and clear.
> If the requirements are abstract, write concrete user stories

**User Stories:**

1. As a content creator, I want to input a simple topic or idea (e.g., "calendar hygiene for sales teams") and have the system generate platform-specific content variations so that I don't have to start from a blank page.

2. As a content creator, I want the system to maintain my unique voice, constraints, and brand pillars across all generated content so that my audience experiences consistency even when using AI assistance.

3. As a content creator, I want to configure my target platforms (e.g., LinkedIn, Substack, X/Twitter), content formulas, and constraints during an initial setup, which the system stores and references for future generations.

4. As a content creator, I want each generated piece to be scored for predicted performance (relatability, virality) so that I can prioritize which content to publish.

5. As a content creator, I want the system to suggest visual hooks or media types for each piece of content so that I can prepare accompanying assets efficiently.

6. As a content creator, I want the system to enforce my "hard constraints" (e.g., words I never use, formatting rules, topics to avoid) automatically so that I don't have to manually check every output.

## Flow Design

> Notes for AI:
> 1. Consider the design patterns of agent, map-reduce, rag, and workflow. Apply them if they fit.
> 2. Present a concise, high-level description of the workflow.

### Applicable Design Pattern:

1. **RAG (Retrieval-Augmented Generation)**: Retrieve the user's stored profile (voice attributes, pillars, historical content preferences) to ground generation in their specific brand context.
2. **Map-Reduce**: Map a single user topic into multiple platform-specific content variants, then reduce through scoring to identify top performers.
3. **Agentic Validation**: Use an agent-like validation step to enforce user-specific constraints (tone, forbidden words, structural rules) before finalizing output.
4. **Workflow**: Sequential processing from profile retrieval → input capture → strategy selection → parallel generation → validation → scoring → assembly.

### Flow high-level Design:

1. **Profile Retrieval Node**: Load the user's stored profile (voice, pillars, platforms, constraints) or trigger profile creation if none exists.
2. **Input Capture Node**: Capture the user's topic, intent, target platforms, and any specific context or angle they want to explore.
3. **Strategy Selection Node**: Determine which content formulas/templates to apply based on the target platforms and user profile (e.g., "Authentic Friction" for Substack, "Viral Leverage" for LinkedIn).
4. **Content Generation Node (Batch)**: Generate content variants in parallel for each target platform using the selected formulas and user profile constraints.
5. **Validation Node (Batch)**: Check each generated piece against the user's hard constraints (forbidden words, tone violations, formatting rules).
6. **Scoring Node (Batch)**: Score validated content for relatability and platform-specific virality metrics.
7. **Output Assembly Node**: Format results with platform tags, scores, visual suggestions, and scheduling metadata.

```mermaid
flowchart TD
    profile[Profile Retrieval Node] --> input[Input Capture Node]
    input --> strategy[Strategy Selection Node]
    strategy --> generation[Content Generation Node Batch]
    generation --> validation[Validation Node Batch]
    validation --> scoring[Scoring Node Batch]
    scoring --> assembly[Output Assembly Node]
    assembly --> final[Content Calendar Output]
    
    subgraph User Profile Store
        voice[Voice Attributes]
        pillars[Brand Pillars]
        constraints[Hard Constraints]
        templates[Content Formulas]
    end
    
    profile --> voice
    profile --> pillars
    profile --> constraints
    strategy --> templates
```

## Utility Functions

> Notes for AI:
> 1. Understand the utility function definition thoroughly by reviewing the doc.
> 2. Include only the necessary utility functions, based on nodes in the flow.

1. **Call LLM** (`utils/call_llm.py`)
   - *Input*: prompt (str), system_role (str), temperature (float, default 0.7), model_config (dict)
   - *Output*: response (str)
   - *Used by*: Content Generation Node, Scoring Node, Validation Node

2. **Get Embedding** (`utils/get_embedding.py`)
   - *Input*: text (str)
   - *Output*: vector of 3072 floats
   - *Used by*: Profile Retrieval Node (to retrieve relevant profile segments), Strategy Selection Node (to match topic with historical successful content patterns)

3. **Validate Constraints** (`utils/validate_constraints.py`)
   - *Input*: text (str), constraint_profile (dict containing forbidden_words, required_patterns, tone_checks)
   - *Output*: is_valid (bool), violations (list of dicts with type and suggestion), corrected_text (str)
   - *Used by*: Validation Node to enforce user-specific guardrails

4. **Store Profile** (`utils/store_profile.py`)
   - *Input*: user_id (str), profile_data (dict)
   - *Output*: success (bool), version_id (str)
   - *Used by*: Profile Retrieval Node (when creating/updating profiles)

5. **Load Profile** (`utils/load_profile.py`)
   - *Input*: user_id (str)
   - *Output*: profile_data (dict) or null if not exists
   - *Used by*: Profile Retrieval Node

## Node Design

### Shared Store

> Notes for AI: Try to minimize data redundancy

The shared store structure is organized as follows:

```python
shared = {
    "user": {
        "user_id": str,
        "profile": {
            "voice_attributes": {
                "tone": str,              # e.g., "calm, grounded, precise, assured—never loud"
                "sentence_style": str,    # e.g., "clear, declarative statements; minimal jargon; short paragraphs"
                "forbidden_words": list,  # e.g., ["move fast and break things", "hustle", "crush it", "game-changer", "leverage", "synergies"]
                "forbidden_punctuation": list,  # e.g., ["em_dash", "double_spaces"]
                "signature_phrases": list, # e.g., ["If it feels rushed, then it's wrong"]
                "structural_preferences": dict,  # e.g., {"em_dashes": False, "paragraph_max_lines": 3, "use_oxford_comma": True, "active_voice": True}
                "point_of_view": str      # e.g., "use you/your instead of me/my/I"
            },
            "brand_pillars": [
                {
                    "name": str,          # e.g., "Responsible AI"
                    "description": str,   # e.g., "AI isn't dangerous because it's powerful—it's dangerous when people don't understand how it fails"
                    "topics": list        # e.g., ["AI failure modes", "digital safety", "shadow AI governance"]
                },
                {
                    "name": str,          # e.g., "AI as Leverage"
                    "description": str,   # e.g., "The executives who win won't be replaced by AI—they'll be augmented by it"
                    "topics": list        # e.g., ["AI as Chief of Staff", "10x Individual Contributor", "AI Champions"]
                },
                {
                    "name": str,          # e.g., "Systems Thinking"
                    "description": str,   # e.g., "Clarity doesn't come from working harder—it comes from better systems"
                    "topics": list        # e.g., ["voice-to-action workflows", "calendar hygiene", "ecosystem engines"]
                },
                {
                    "name": str,          # e.g., "Staying Human"
                    "description": str,   # e.g., "Credibility compounds when insight is earned, not performed"
                    "topics": list        # e.g., ["constraint to clarity", "trust-first leadership", "20% time"]
                }
            ],
            "platform_configs": [
                {
                    "platform": str,           # e.g., "linkedin"
                    "content_types": list,     # e.g., ["Article", "Post w/ Image"]
                    "content_formulas": list,  # e.g., ["Viral Leverage", "Stated Contrast"]
                    "optimal_length": dict,    # e.g., {"article": "800-1200 words", "post": "150-300 words"}
                    "visual_hook_types": list, # e.g., ["Article Screenshot", "Creator A-Roll", "Split Screen", "Text Overlay"]
                    "forbidden_ctas": list     # e.g., ["What do you think?", "Let me know in the comments", "Agree?"]
                },
                {
                    "platform": str,           # e.g., "substack"
                    "content_types": list,     # e.g., ["Daily Note"]
                    "content_formulas": list,  # e.g., ["Authentic Friction"]
                    "optimal_length": dict,    # e.g., {"daily_note": "150-250 words"}
                    "visual_hook_types": list, # e.g., ["B-roll overlay", "Text screenshot"]
                    "narrative_arcs": list     # e.g., ["Constraint → Clarity", "Builder to Interpreter", "Augmented Leader"]
                }
            ],
            "hard_constraints": {
                "never_use": list,         # words/phrases to ban
                "always_include": list,    # required elements
                "formatting_rules": dict,  # e.g., {"em_dashes": False, "max_emojis": 0, "contractions": "allowed", "sentence_max_words": 25}
                "style_violations_to_check": list  # e.g., ["passive_voice", "overly_formal_tone", "condescending_language"]
            },
            "weekly_themes": [
                {
                    "week": str,             # e.g., "1/19 - 1/23"
                    "theme": str,            # e.g., "Navigating Failure & Risk"
                    "pillars": list,         # e.g., ["Responsible AI", "Systems Thinking"]
                    "holiday": str           # e.g., "MLK Day (1/19)" or null
                }
            ]
        }
    },
    "current_session": {
        "input_topic": str,        # The user's raw topic/idea, e.g., "Calendar Hygiene for Sales"
        "context_notes": str,      # Additional context provided
        "target_platforms": list,  # Platforms to generate for, e.g., ["linkedin", "substack"]
        "selected_pillar": str,    # Which brand pillar this maps to, e.g., "Systems Thinking"
        "content_angle": str,      # The strategic angle (e.g., "contrarian", "educational")
        "weekly_theme_context": str # Current week's theme if applicable
    },
    "generation_strategy": {
        "formulas_by_platform": dict,  # Platform -> Formula mapping
        "tone_guidance": str,
        "reference_examples": list     # Similar past content to emulate
    },
    "generated_content": [
        {
            "id": str,
            "platform": str,
            "content": str,
            "formula_used": str,       # e.g., "Authentic Friction" or "Viral Leverage"
            "pillar_alignment": str,
            "validation_status": {
                "passed": bool,
                "violations": list       # e.g., ["em_dash_found", "forbidden_word: hustle"]
            },
            "scores": {
                "relatability": int,     # 1-10
                "virality": int,         # 1-10 (platform specific)
                "voice_alignment": int   # 1-10
            },
            "visual_suggestion": str,    # e.g., "Article Screenshot with arrow highlight"
            "metadata": {
                "word_count": int,
                "has_cta": bool,
                "hook_type": str,
                "em_dash_count": int      # Should be 0 for strict profiles
            }
        }
    ],
    "output": {
        "content_variants": list,  # All generated options
        "recommended": list,       # Top 3 by score
        "schedule_ready": list     # Formatted for calendar insertion with dates
    }
}
```

### Node Steps

> Notes for AI: Carefully decide whether to use Batch/Async Node/Flow.

1. **Profile Retrieval Node**
   - *Purpose*: Load the user's stored profile or initialize profile creation if first-time user
   - *Type*: Regular
   - *Steps*:
     - *prep*: Read `user.user_id` from shared store
     - *exec*: Call `load_profile()` to retrieve profile; if null, trigger interactive profile creation:
       - Collect voice attributes (tone descriptors, forbidden words, structural preferences)
       - Define brand pillars (name, description, associated topics)
       - Configure platform settings (content formulas, optimal lengths, visual types)
       - Establish hard constraints (formatting rules, banned punctuation like em dashes, prohibited phrases)
       - Store via `store_profile()`
     - *post*: Write `user.profile` to shared store

2. **Input Capture Node**
   - *Purpose*: Capture the user's topic, intent, and target parameters for this content generation session
   - *Type*: Regular
   - *Steps*:
     - *prep*: Check `user.profile` exists
     - *exec*: 
       - Capture `current_session.input_topic` (e.g., "Calendar Hygiene for Sales")
       - Determine `target_platforms` (e.g., ["linkedin", "substack"])
       - Use LLM to analyze topic and auto-suggest `selected_pillar` by matching against `user.profile.brand_pillars` topics
       - Suggest `content_angle` based on pillar (e.g., "Operational Excellence" angle for Systems Thinking pillar)
     - *post*: Write to `current_session` in shared store

3. **Strategy Selection Node**
   - *Purpose*: Determine which content formulas and angles to apply for each target platform based on user profile and topic
   - *Type*: Regular (with RAG)
   - *Steps*:
     - *prep*: Read `current_session` and `user.profile.platform_configs`
     - *exec*: 
       - Map platform to formula:
         - LinkedIn: "Viral Leverage" (Stated Contrast: common belief vs. contrarian reality, Max Alignment across text/visual/spoken hooks)
         - Substack: "Authentic Friction" (Hook → Contrast → Friction → Punchline, no CTA)
       - Retrieve current weekly theme from `user.profile.weekly_themes` if applicable
       - Use `get_embedding()` to find similar successful past topics for reference
     - *post*: Write `generation_strategy` to shared store including `formulas_by_platform`

4. **Content Generation Node**
   - *Purpose*: Generate platform-specific content variants in parallel using the user's voice profile and selected formulas
   - *Type*: Batch (one task per platform-formula combination)
   - *Steps*:
     - *prep*: Read `generation_strategy`, `current_session`, and `user.profile.voice_attributes`
     - *exec*: 
       - For LinkedIn (Viral Leverage formula):
         - Generate Stated Contrast opening (common belief vs. contrarian reality)
         - Ensure alignment between text hook, visual suggestion, and spoken hook
         - Suggest visual hook type (e.g., "Article Screenshot", "Creator A-Roll", "Split Screen")
         - Maintain voice: calm, grounded, precise, no em dashes, no hype words
       - For Substack (Authentic Friction formula):
         - Generate Hook: scroll-stopping observation of corporate friction (e.g., "The Approval Tax")
         - Generate Contrast: anchor in user's history/experience
         - Generate Friction: identify failure of trust/culture (not technical)
         - Generate Punchline: short, sharp truth without cheesy CTA
       - Generate 2-3 variants per platform for diversity
     - *post*: Append generated items to `shared.generated_content` with metadata (formula_used, platform)

5. **Validation Node**
   - *Purpose*: Enforce hard constraints (forbidden words, formatting rules, tone checks) on all generated content
   - *Type*: Batch (parallel validation of all generated items)
   - *Steps*:
     - *prep*: Read `generated_content` and `user.profile.hard_constraints`
     - *exec*: 
       - For each content item, call `validate_constraints()` to check:
         - No em dashes (strict check for profiles with `em_dashes: False`)
         - No forbidden words ("hustle", "crush it", "move fast and break things")
         - No forbidden CTAs ("What do you think?", "Let me know in the comments")
         - Active voice usage
         - Sentence length limits (e.g., max 25 words)
         - Oxford comma usage if required
         - Proper contraction usage
       - Auto-correct if possible or flag for review
     - *post*: Update each item's `validation_status` in `generated_content`; filter out or mark items that fail critical constraints

6. **Scoring Node**
   - *Purpose*: Evaluate each validated content piece for predicted performance metrics
   - *Type*: Batch
   - *Steps*:
     - *prep*: Read validated items from `generated_content`
     - *exec*: 
       - For each item, call `call_llm()` with scoring rubric:
         - Relatability (1-10): Connection to target audience pain points, use of "you/your" vs "me/my/I"
         - Virality (1-10): Hook strength, contrast distance, curiosity loop effectiveness, alignment of text/visual/spoken hooks
         - Voice Alignment (1-10): Adherence to calm/grounded tone, absence of hype, structural preferences
       - Apply platform-specific weighting (e.g., LinkedIn weights virality higher, Substack weights relatability higher)
     - *post*: Update `scores` for each item in `generated_content`

7. **Output Assembly Node**
   - *Purpose*: Format and rank the final content variants for user review and scheduling
   - *Type*: Regular
   - *Steps*:
     - *prep*: Read all scored items from `generated_content`
     - *exec*: 
       - Sort by composite score (weighted average of relatability, virality, voice alignment)
       - Select top performers (relatability >= 8)
       - Format into calendar-ready structure:
         - Platform-specific formatting (LinkedIn Article vs. Post vs. Substack Note)
         - Visual hook suggestions with specific types (e.g., "Article Screenshot with arrow", "Creator B-Roll")
         - Pillar tags and theme alignment
         - Scheduled dates based on weekly themes
     - *post*: Write `output.content_variants`, `output.recommended` (top 3), and `output.schedule_ready` to shared store

### Example Configuration

**Voice Attributes:**
- Tone: "Calm, grounded, precise, assured—never loud, rushed, or 'AI bro'"
- Sentence Style: "Clear, declarative statements; minimal jargon; short paragraphs; intentional pauses; confident restraint"
- Forbidden Words: ["move fast and break things", "hustle", "crush it", "game-changer", "leverage", "synergies", "disrupt"]
- Forbidden Punctuation: ["em_dash", "double_spaces_after_period"]
- Structural Preferences: {"em_dashes": False, "paragraph_max_lines": 3, "use_oxford_comma": True, "active_voice": True, "contractions": "allowed", "sentence_max_words": 25}

**Brand Pillars:**
1. Responsible AI: "AI isn't dangerous because it's powerful—it's dangerous when people don't understand how it fails"
2. AI as Leverage: "The executives who win won't be replaced by AI—they'll be augmented by it"  
3. Systems Thinking: "Clarity doesn't come from working harder—it comes from better systems"
4. Staying Human: "Credibility compounds when insight is earned, not performed"

**Content Formulas:**
- **Authentic Friction** (Substack): Hook (corporate friction observation) → Contrast (anchor in history) → Friction (trust/culture failure) → Punchline (no CTA)
- **Viral Leverage** (LinkedIn): Stated Contrast (common vs. contrarian) → Max Alignment (text/visual/spoken) → Visual Hook Suggestion

**Hard Constraints:**
- Never use em dashes—use en dashes or commas instead
- No typical CTAs: "What do you think?", "Let me know in the comments", "Agree?"
- Avoid "me/I" framing; prefer "you/your" for direct relatability
- No "move fast and break things" energy; focus on systems without hustle