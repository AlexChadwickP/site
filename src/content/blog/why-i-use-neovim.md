# Why I Chose Neovim

I'm a software engineer with a busy head. Thoughts arrive fast, decisions need to happen faster, and anything that slows down the gap between
*realising what I need to do* and *doing it* is a genuine productivity problem for me. That's the lens through which I eventually found myself in Neovim - and why I've stayed.

## The moment I got fed up

It wasn't one thing. It was an accumulation.

Waiting 10+ seconds to open a file. Hunting through nested menus with a mouse to find an option I needed once a week. Watching my editor load a dozen features I'd never touched, all of which apparently needed to initialise before I could type. Modern UIs replacing text with icons, making everything feel like a guessing game. And underneath all of it, a growing sense that my editor was designed for the average developer - which meant it was designed for nobody in particular.

VS Code and JetBrains are genuinely excellent tools. I'm not here to dismiss them. But they make choices on your behalf, and when those choices don't fit you, you feel it constantly.

## "You get nothing. Tell me what you want."

That's what Neovim felt like on day one - and I mean that as a compliment.

Most editors hand you a fully furnished apartment and say "make yourself at home." Neovim hands you an empty room. No furniture, no curtains, not even a light switch at first. You have to ask for everything. And the deal it makes with you is: *you'll get exactly what you ask for, without anything you didn't.*

For most people, that sounds exhausting. For me, it sounded like relief.

My config has telescope for fuzzy finding, neogit, neotest, toggleterm, and a handful of other tools. It's not sparse - but every single thing in it is there because I put it there, because I needed it. There's no feature sitting in a submenu that I'll never open. There's no tab bar I didn't ask for. The editor reflects my workflow, not someone else's idea of what my workflow should be.

And crucially, it evolves. I used to have Oil.nvim for file management. I don't navigate with it anymore - I fuzzy find everything - so I only kept it around to create files and directories. Once I have a keybind that does just that, Oil goes. That's a trivial thing to set up. Most editor configs only go one direction: features accumulate, cruft builds up, and you quietly make peace with tools you never use. Neovim goes both ways. When you outgrow something, you remove it. The config shrinks just as naturally as it grows.

## How I navigate code now

Before Neovim, I spent a lot of time in file trees. Opening folders, collapsing them, scrolling. On anything larger than a small project, I'd often spend more time finding the file than editing it.

Neovim pushed me toward fuzzy finding - searching by file name or file contents - and it changed how I relate to a codebase. With a file tree, you're browsing. With fuzzy finding, you're recalling. You have to have some idea of what you're looking for, which means you have to have thought about it first.

That sounds like a downside. In practice, it's made me significantly more deliberate about where I'm going and why. And the side effect I didn't expect: I know my codebases better. Fuzzy finding engrains the structure in your head. You start building a mental map of which modules relate to which, because you're navigating by memory rather than by sight. Needing to have the neatest project structure becomes a nice-to-have rather than a necessity - I navigate the same way regardless.

The global search in most IDEs always felt like a "find a string" tool to me. Useful, but blunt. Fuzzy finding feels more like *thinking about what I need to work on next.* It's hard to define precisely, but the intent behind the action is different.

## Focus as a feature

My editing environment is one buffer. No tabs. No icons. No open panels showing me my git status, file tree, debug console, and terminal all at once. When I'm editing, I edit. When I want to navigate, I open navigation. When I'm debugging, I see debug tools. When I want a scratch buffer, I'm in a scratch buffer.

This isn't minimalism for its own sake. It's about cognitive load. Every tool your editor shows you that you're not currently using is a small tax on your attention. Multiply that by hours, and it's not small anymore. The seconds lost waiting for things to load matter less to me than the constant low-level noise of a busy UI asking to be noticed.

Neovim is quiet. When it has nothing to show me, it shows me nothing. That focused silence is the thing I'd miss most if I went back.

## Is it for everyone?

No. And I want to be honest about that.

It took me a solid week of working exclusively in Neovim before I felt any productivity gains at all. A week of fumbling, looking things up, feeling slower than I was the day before. That's the cost of entry, and it's a real one.

I also think the reason Neovim works so well for me is partly specific to how my brain works. I'm scatter-brained. I have a busy head. If I don't act on a thought the moment it arrives, there's a real chance it's gone - and gone thoughts mean missed things, doubled-back work, broken flow. So the speed at which I can action an intention matters to me in a way it might not matter to everyone.

If your current editor isn't slowing you down, there's no reason to switch. The learning curve is front-loaded and steep, and the payoff is real but personal.

But if you recognise any of what I've described - the friction, the noise, the feeling of fighting your tools rather than using them - it's worth a week of your time to find out. You might discover that what you actually wanted was an empty room, and the chance to furnish it yourself.
