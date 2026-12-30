# Arnav Goel

I'm an **information security analyst** and software developer. I investigate suspicious sign-ins, endpoint alerts and cloud activity. The question I keep coming back to is **what does the evidence actually prove?** A successful sign-in tells me an account was used. Figuring out who used it takes more work.

I bring that same curiosity to the tools I build: show the evidence behind a decision, and be clear about what the tool can't tell you.

## Selected projects

- **[IAMScope](https://github.com/arncv/someawsthingy)** · Python, FastAPI, React  
  Why can an IAM user read an S3 object even when their permissions boundary doesn't allow it? Explore four synthetic cases, trace the matching policy statements and compare the result before and after a policy change. The [model](https://github.com/arncv/someawsthingy/blob/main/docs/model.md) covers same-account object reads and flags unsupported inputs rather than guessing.

- **[StegaCode](https://github.com/arncv/StegaCode)** · Rust  
  A CLI and library for hiding files in PNG images. It calculates capacity before encoding, supports optional password encryption and checks the payload before writing a recovered file. The [format specification](https://github.com/arncv/StegaCode/blob/main/docs/format.md) explains the byte layout and why a checksum alone can't authenticate a file.

- **[DevSecGuard](https://github.com/arncv/DevSecGuard)** · TypeScript, Next.js, MongoDB  
  A GitHub repository scanner that flags potential secret leaks and patterns associated with SQL injection and cross-site scripting. The dashboard lets you filter findings by severity and review past scans.

## Beyond security

I started out building web apps with friends at hackathons. You can find those projects on [Devpost](https://devpost.com/arncv). I also wrote [YetAnotherShell](https://github.com/arncv/YetAnotherShell), a Rust shell that handles pipes and, if you ask nicely, roasts you.
