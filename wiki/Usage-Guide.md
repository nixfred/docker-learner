# Usage Guide - Master the Docker Learning Platform

This comprehensive guide covers all platform features, navigation tips, and best practices for an optimal learning experience.

## 🎮 Platform Controls

### Navigation Methods

#### Sidebar Navigation
- Click any module to jump directly to it
- Visual indicators show completion status:
  - 🔵 Blue: Current module
  - ✅ Green: Completed module
  - ⚪ Gray: Not started

#### Keyboard Shortcuts
| Shortcut | Action | Context |
|----------|--------|---------|
| `Alt + N` | Next lesson | Advances to next step |
| `Alt + P` | Previous lesson | Returns to previous step |
| `Alt + M` | Module overview | Shows current module summary |
| `Alt + S` | Search | Opens search dialog |
| `Alt + C` | Copy command | Copies last command to clipboard |
| `Alt + H` | Help | Shows keyboard shortcuts |
| `Alt + T` | Toggle theme | Switch dark/light mode |
| `Esc` | Close dialog | Closes any open modal |
| `Space` | Pause/Resume | In timed exercises |

#### Progress Bar Navigation
- Click anywhere on the progress bar to jump to that lesson
- Hover to see lesson titles
- Completed lessons show in green

### Command Interaction

#### Copy Commands
Three ways to copy Docker commands:
1. **Click the copy button** - Icon appears on hover
2. **Double-click the command** - Auto-selects and copies
3. **Keyboard shortcut** - Alt+C for last command

#### Command Execution Flow
```
Platform Display → Copy → Your Terminal → Execute → Verify
```

#### Syntax Highlighting
Commands are color-coded for clarity:
- 🔵 **Blue**: Docker commands
- 🟢 **Green**: Parameters and flags
- 🟡 **Yellow**: User-defined values
- 🔴 **Red**: Important warnings

## 📚 Learning Features

### Step-by-Step Progression

#### Lesson Structure
Each lesson follows this pattern:
1. **Concept Introduction** - What you'll learn
2. **Command Explanation** - Breaking down the syntax
3. **Interactive Example** - Try it yourself
4. **Expected Output** - What you should see
5. **Verification Checkbox** - Confirm completion

#### Unlocking Content
- Complete current step to unlock next
- Can't skip ahead without completion
- Can always review completed content

### Interactive Elements

#### Try It Yourself Sections
```docker
# Example command to try
docker run -it ubuntu:latest /bin/bash

# What this does:
# -it: Interactive terminal
# ubuntu:latest: Image to use
# /bin/bash: Command to run
```

#### Verification Checkboxes
- ☐ Click to confirm you've completed the step
- ☑ Automatically saves progress
- Required to proceed to next lesson

#### Quick Actions Menu
Right-click any command for:
- Copy command
- View documentation
- See similar examples
- Add to favorites

## 💾 Progress Management

### Automatic Saving
- Progress saves every 30 seconds
- Saves on each step completion
- Saves when switching modules
- No manual save needed

### Progress Indicators

#### Module Level
```
Module 1: Environment Setup ████████░░ 80% (4/5 lessons)
Module 2: Working with Images ██████████ 100% ✅
Module 3: Container Management ░░░░░░░░░░ 0% (0/6 lessons)
```

#### Overall Progress
- Dashboard shows total completion percentage
- Time spent on each module tracked
- Estimated time remaining displayed

### Data Management

#### Export Progress
1. Click Settings → Export Progress
2. Choose format:
   - JSON (recommended)
   - CSV (for spreadsheets)
3. Save file locally

#### Import Progress
1. Click Settings → Import Progress
2. Select your backup file
3. Choose merge or replace option
4. Confirm import

#### Reset Progress
⚠️ **Warning**: This cannot be undone!
1. Settings → Reset Progress
2. Select specific module or all
3. Type "CONFIRM" to proceed
4. Progress cleared, content unlocked

## 🔍 Search Functionality

### Search Capabilities
- **Full-text search** across all modules
- **Command search** for specific Docker commands
- **Concept search** for Docker topics
- **Filter by module** for targeted results

### Search Syntax
| Query | Finds |
|-------|-------|
| `docker run` | All instances of this command |
| `"port mapping"` | Exact phrase matches |
| `volume OR mount` | Either term |
| `module:3 network` | "network" in Module 3 only |

### Search Results
- Highlighted matches in context
- Direct links to lessons
- Module and lesson indicators
- Relevance scoring

## 🎨 Customization Options

### Theme Settings

#### Dark Mode (Default)
- Reduced eye strain
- Better for long sessions
- Optimized contrast

#### Light Mode
- Better for bright environments
- Print-friendly
- Classic documentation feel

### Display Preferences

#### Font Size
- Small (14px)
- **Medium (16px)** - Default
- Large (18px)
- Extra Large (20px)

#### Code Block Settings
- Line numbers: On/Off
- Word wrap: On/Off
- Syntax highlighting: Multiple themes

#### Layout Options
- Sidebar: Fixed/Collapsible
- Progress bar: Top/Bottom/Hidden
- Navigation: Compact/Expanded

## 📊 Performance Tracking

### Metrics Dashboard
Access via Settings → Metrics:

#### Time Tracking
- Total learning time
- Time per module
- Average lesson duration
- Active vs idle time

#### Command Statistics
- Commands copied: 142
- Commands favorited: 23
- Most used commands list

#### Learning Patterns
- Peak learning hours
- Consistency streak
- Module difficulty ratings

### Achievement System

#### Badges
- 🏃 **Quick Learner** - Complete module in one session
- 📚 **Scholar** - Read all documentation links
- 🔍 **Explorer** - Use search 50+ times
- 💯 **Perfectionist** - 100% completion rate
- 🚀 **Speed Runner** - Fastest completion time

## 🛠️ Advanced Features

### Command Palette
Press `Ctrl+K` (or `Cmd+K` on Mac):
- Quick navigation to any lesson
- Run platform commands
- Access settings
- Search documentation

### Favorites System
Mark important commands:
1. Click star icon next to command
2. Access via Favorites tab
3. Organize into collections
4. Export favorites list

### Notes Feature
Add personal notes to lessons:
- Click note icon in lesson
- Markdown supported
- Synchronized with progress
- Searchable content

### Practice Mode
- Timed challenges
- Random command exercises
- No hints or help
- Score tracking

## 🔧 Troubleshooting Common Issues

### Platform Issues

#### Progress Not Saving
```javascript
// Check localStorage in console
localStorage.getItem('dockerLearnerProgress')

// Clear and retry
localStorage.clear()
location.reload()
```

#### Slow Performance
1. Clear browser cache
2. Disable unnecessary extensions
3. Close other tabs
4. Try different browser

#### Display Problems
- Reset zoom to 100%
- Check display settings
- Update browser
- Disable custom CSS

### Learning Issues

#### Stuck on a Lesson
- Review previous lessons
- Check Docker daemon status
- Verify command syntax
- Use hint system

#### Commands Not Working
1. Ensure Docker is running
2. Check for typos
3. Verify prerequisites
4. Consult error messages

## 💡 Pro Tips

### Efficiency Hacks
1. **Use dual monitors** - Platform on one, terminal on other
2. **Create aliases** - For frequently used commands
3. **Take breaks** - Every 45 minutes for retention
4. **Practice typing** - Don't just copy commands
5. **Read errors** - They're learning opportunities

### Learning Strategies
1. **Complete modules in order** - They build on each other
2. **Practice immediately** - Run every command shown
3. **Experiment safely** - Use test containers
4. **Document learnings** - Use notes feature
5. **Review regularly** - Revisit completed modules

### Time Management
- **Set daily goals** - One lesson minimum
- **Block time** - Dedicated learning slots
- **Track progress** - Use metrics dashboard
- **Stay consistent** - Regular practice > marathon sessions

## 🎯 Best Practices

### For Beginners
1. Don't rush - Understanding > Speed
2. Run every command yourself
3. Read error messages carefully
4. Ask questions in discussions
5. Review fundamentals often

### For Intermediate Users
1. Try variations of commands
2. Build your own examples
3. Combine learned concepts
4. Help others in forums
5. Challenge yourself with practice mode

### For Advanced Users
1. Focus on production patterns
2. Optimize your workflows
3. Contribute improvements
4. Mentor beginners
5. Apply in real projects

## 🔗 Quick Reference

### Essential Commands
```bash
# Check Docker installation
docker --version

# View running containers
docker ps

# Stop all containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -a -q)

# Clean up system
docker system prune -a
```

### Platform Commands
- **Save Progress**: Automatic
- **Export Data**: Settings → Export
- **Reset Module**: Module Menu → Reset
- **Report Issue**: Help → Report Bug
- **View Shortcuts**: Press `?`

## 📱 Mobile & Tablet Tips

### Tablet Usage (Recommended)
- Use landscape orientation
- Enable desktop mode if needed
- Use external keyboard for shortcuts
- Pinch to zoom code blocks

### Mobile Usage (Limited)
- Best for reviewing concepts
- Not recommended for exercises
- Use read-only mode
- Save commands for later

## 🚀 Getting Started Checklist

- [ ] Docker installed and verified
- [ ] Browser updated to latest version
- [ ] Keyboard shortcuts learned
- [ ] Theme preference set
- [ ] First module started
- [ ] Progress tracking confirmed
- [ ] Terminal ready for commands

---

**Need more help?** Check our [FAQ](FAQ) | [Troubleshooting](Troubleshooting) | [Community Forum](https://github.com/yourusername/docker-learner/discussions)

**Ready to learn?** [Start Module 1](Module-1-Details) or return to [Home](Home)

*Tip: Press `?` anytime for help within the platform!*