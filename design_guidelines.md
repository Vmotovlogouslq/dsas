# Design Guidelines: Mestre Serena Chatbot - WhatsApp Style

## Design Approach
**Reference-Based Approach**: Clone of WhatsApp chat interface with specific branding for spiritual/astrology consulting service. The design must replicate the exact conversational flow and visual aesthetics shown in the provided screenshots.

## Core Design Principles
1. **Conversational Authenticity**: Replicate WhatsApp's familiar chat experience to build trust and engagement
2. **Progressive Disclosure**: Reveal information step-by-step through the conversation flow
3. **Emotional Connection**: Use typing animations, audio messages, and personalized responses to create intimacy
4. **Seamless Media Integration**: Videos, audios, and images embedded naturally within the chat flow

## Color Palette

**Chat Interface Colors:**
- Background: Off-white/Cream (40 15% 95%)
- Mestre Serena Messages (sent): Aqua Green (160 45% 85%)
- User Messages (received): White (0 0% 100%)
- Primary CTA Buttons: Vibrant Green (145 70% 45%)
- Secondary Buttons: Light Green outline (145 50% 80%)
- Text Primary: Dark Gray (0 0% 20%)
- Text Secondary: Medium Gray (0 0% 45%)
- Timestamps: Light Gray (0 0% 60%)

## Typography

**Font Stack:**
- Primary: System fonts for authentic chat feel: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif
- Message Text: 15px/1.4 regular weight
- Button Text: 14px/1.2 medium weight
- Timestamps: 11px/1.2 regular weight
- Names: 13px/1.3 semibold weight

## Layout System

**Container Structure:**
- Mobile-first design (max-width: 480px centered)
- Chat messages: Tailwind spacing units of 2, 3, 4, and 6
- Message padding: px-4 py-3
- Section spacing: my-4 between message groups
- Avatar size: w-10 h-10 rounded-full

**Message Alignment:**
- Mestre Serena (left): flex-start with avatar
- User responses (right): flex-end without avatar
- Maximum message width: 75% of container

## Component Library

### Chat Messages
- **Text Bubbles**: Rounded corners (rounded-2xl), drop shadow, max-width constraints
- **Typing Indicator**: Three animated dots in aqua bubble
- **Timestamps**: Small text below each message group
- **Avatar**: Circular profile image of Mestre Serena (left side only)

### Media Components
- **Video Embed**: YouTube iframe, 16:9 aspect ratio, rounded corners, centered in chat
- **Audio Player**: Custom HTML5 audio with play/pause, progress bar, aqua accent color
- **Image Display**: Full-width within message constraints, rounded corners, loading states

### Interactive Elements
- **Selection Buttons**: Grid layout for zodiac signs (3 columns), numbered options (1-4+), yes/no choices
- **Tarot Card Selection**: Card images in grid, highlight selected state, multi-select capability
- **Text Input Field**: Bottom-fixed, rounded input with green send button, microphone icon
- **Primary CTA**: Large green button "CLIQUE AQUI PARA PREENCHER SEUS DADOS", pulsing animation

### Content Sections
- **Testimonials**: Customer photo + text overlay, grid layout, before/after effect
- **Offer Display**: Price badge (R$ 39,90), urgency messaging, value bullets
- **Image Generation**: Blurred placeholder → reveal animation for "alma gêmea" drawing

## Animations

**Critical Animations:**
1. **Typing Effect**: Simulate natural typing with 30-50ms per character delay
2. **Message Appearance**: Fade-in + slide-up (duration: 300ms)
3. **Dot Typing Indicator**: Three dots bouncing with staggered delays
4. **Auto-scroll**: Smooth scroll to latest message (behavior: smooth)
5. **Button Pulse**: Subtle scale animation on final CTA (1s interval)
6. **Image Reveal**: Blur filter removal on soulmate drawing (1s transition)

## User Flow Architecture

**Sequential Steps (20 screens):**
1. Welcome video + introduction
2. Name input
3. Zodiac sign selection (12 buttons)
4. Birth date input
5. Deep lines question (1-4+ buttons)
6. Relationship status (Yes/No)
7. Tarot card selection (multiple cards)
8. Audio message + explanation
9. Testimonials gallery
10. Offer presentation (R$ 39,90)
11. Soulmate drawing generation
12. Final CTA → Checkout redirect

**State Management:**
- Store user inputs progressively
- Enable/disable send button based on input validity
- Show loading states during transitions
- Maintain conversation history

## Responsive Behavior

**Mobile (Primary - 375px+):**
- Full-width chat interface
- Single-column button grids
- Sticky input field at bottom
- Touch-optimized button sizes (min 44px height)

**Desktop (768px+):**
- Centered chat container (max 480px)
- Maintain mobile chat aesthetics
- Optional sidebar with branding (not required)

## Configuration Requirements

**Easy Media Replacement:**
```
Create clearly commented sections for:
- Welcome video URL (YouTube embed)
- Audio message URLs (array of sources)
- Testimonial image URLs (array with names)
- Soulmate drawing image URL
- Mestre Serena avatar URL
- Checkout page URL (final redirect)
```

## Images

**Required Images:**
1. **Avatar**: Mestre Serena profile photo (40x40px, circular)
2. **Testimonials**: 6-8 customer couple photos with drawings (varies)
3. **Tarot Cards**: Individual card images for selection (aspect ratio 2:3)
4. **Soulmate Drawing**: Generated artwork image (blur-to-reveal)
5. **No hero image** - chat interface starts immediately

**Image Treatment:**
- All images rounded-xl corners
- Drop shadows for depth
- Lazy loading for performance
- Compress for mobile optimization