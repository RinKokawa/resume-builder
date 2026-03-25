# Resume Builder

Generate personal resume webpages from JSON data.

## Features

- **Web Version** - 5 style options, suitable for online display
- **Print Version** - Clean black & white, ready for PDF export

## Quick Start

1. Copy `resume_template.json` to a new file (e.g., `resume.json`)
2. Fill in your resume information
3. Tell Claude Code: "generate my resume"
4. Choose your preferred style and the webpage will be generated automatically

## Style Options

### Web Version
| Style | Description |
|-------|-------------|
| Tech | Neon colors, sharp angles, glow effects |
| Cyberpunk | Cyber elements, mechanical feel, glitch effects |
| Minimal | Soft colors, rounded corners, clean layout |
| Warm Gradient | Warm tones, gradient background, cozy feel |
| Dark Elegant | Dark background, metallic texture, luxurious |

### Print Version
- Clean Black & White - Standard business style

## File Structure

```
├── resume_template.json   # Resume template
├── resume.json            # Your resume data
├── resume.html            # Web version
├── resume_print.html      # Print version
└── photo.jpg              # Photo (optional)
```

## Usage with Claude Code

This project includes a Claude Code skill (`.claude/skills/resume-builder/SKILL.md`) that automates the resume generation process. Just provide your JSON data and choose a style.

## License

MIT