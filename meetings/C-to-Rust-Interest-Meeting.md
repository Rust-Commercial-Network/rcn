## Dec 8, 2026 \| [C/C++ to Rust Translation - Interest Meeting](https://www.google.com/calendar/event?eid=M3Jja3B1ZmZsYnJnZGJwZWwzaWd1YW1tZXMgbG9yaWxvcnVzc29AcnVzdGZvdW5kYXRpb24ub3Jn)

Attendees:   
[henk.oordt@mainmatter.com](mailto:henk.oordt@mainmatter.com) [Jeffrey Vander Stoep](mailto:jeffv@google.com) [Lori Lorusso](mailto:lorilorusso@rustfoundation.org) [Marco Otte-Witte](mailto:marco.otte-witte@mainmatter.com)[alejandro.vaz.myt@gmail.com](mailto:alejandro.vaz.myt@gmail.com) [mxms@google.com](mailto:mxms@google.com) (Max Shavrick)  
[robert.dinca@wyliodrin.com](mailto:robert.dinca@wyliodrin.com)  
Victor Ciura ([victorciura@microsoft.com](mailto:victorciura@microsoft.com)) \- Microsoft  
Ilya Baryshnikov ([baryshnikov.il@gmail.com](mailto:baryshnikov.il@gmail.com)) \- independent consultant

[FULL TRANSCRIPT](https://docs.google.com/document/d/1FS69SFgpkChxDGfdNs13ZVOqRjs5FfQRt5YwSqG22K4/edit?usp=sharing)

[RECORDING](https://drive.google.com/file/d/1VCHPTvyCRIzsm8mRFKdckOoBDIhUpDFe/view?usp=sharing)

Agenda

Introduction

* Who is leading the initiative \-   
  * Jeff, Android Team @ Google, Security  
  * Henk, Mainmatter, specializing in C to Rust translations  
* What the initiative is about  
  * Lot of parties that are doing this in one way or another \- handcrafted, agentically  
  * Can we bring together best practices, experience, investing in tools, documentation, etc

Attendee Introductions 

* Name, company  
* what their interest is in Rust \- C/C++ interop and how it's being used at their company.  

	  
Max \- Google, Memory Safety

* Lots of tooling exists for high quality rewrites  
* How do we have tooling that keeps up with upstream in the future

Rebecca \- ED of Rust Foundation

* Lots of conversations around this topic but what were your security implications of what you did “did you port all the vulnerabilities?’  
* Looking for extra resources to help with documentation

Marco \- Founder MainMatter

* Lots of pressure on companies to do this, lots of regulations  
* Tools, best practices, how do you automate the process, how can you get consistent results


Victor \- Microsoft Technical lead for Rust

* CoreAI organization  
* Team owns all central tooling for Rust, compilers, libraries, compliance, anything that enables internal rust usage within Microsoft  
* Building the tooling that helps others  
* Secure supply chain and dependency management and formal verification of translations bc human assisted prs are not scaling up

Alejandro

* Maintainer of SmallVec: https\://crates.io/crates/smallvec

Ben, CTO at MLabs consultancy, 

* currently porting the chromecast tool catt to rust  (naturally, it will be called batt)  
* Doing conversions himself, observer

Aaron Todd \- AWS

* Sdks and tooling  
* Rust dependencies instead of c dependencies \- wants to know how ecosystem is evolving

Ilya

* Has previous project on rewriting mixed C/C++ code to Rust  
* Using Rust since 2018  
* Rewriting small libraries to Rust bc of webassembly and browsers  
* Wants to improve the quality of translations

Robert

* my experience porting object oriented languages to functional patterns you generally end up with a lot less code \- both by hand and automated ports  
* How do you handle the break off between languages  
* Edge cases with design patterns  
* How are people doing translations by hand in addition to automated way

Introduce both phases: goals and means

* Phase 1 (Jeffrey) Shared Experience  
  * Information sharing group  
  * Folks can hear about best practices and cutting edge at other companies  
  * Would be nice if people had data to share   
    * Presentations covering best practices \- volunteers to talk about what they are doing  
    * Jeff is ok to do an initial presentation  
  * One of the biggest challenges is that this is happening in an unrestricted/chaotic way  
    * Various levels of quality  
    * Big challenge: Setting a quality baseline   
  * Interested in automation not so much handwritten  
  * Data Wanted: Bug introduction rates, roll back rates, scalability issue, review \- how are people making review more scalable, what does code review look like  
    * Can we do a survey \- to try and get the status quo  
      * Henk & Marco share some ideas to build out w/Lori

* It would be really interesting to see an aggregate study of rust rewrites in general. I imagine something like this already exists…  
  * Does this live somewhere  
  * tsrs has an interesting story 

* Presentations \- try doing these once a month for the next N months  
  * How are you doing it  
  * What are your findings  
  * What is going well  
  * What are your pain points 

Jeff \- google has a mono repo… will capture this from the recording  
	24:30 in to the recording

Microsoft challenge

* Not all teams are on the same page \- some move fast and recklessly, some are very slow to go through the journey and still doing manual stuff but humans are always the filter & control   
  * Wide spectrum \- clashes when it comes to a dependency graph  
    * Sensitive when you have to talk to a team that owns the dependency \- interoperability \- negotiating strategies between teams  
    * Difficulty landing ownership of a translated piece

* Google/broader community \- what is and is not acceptable  
  * Devs want to have some sense of control   
  * Security is helping motivate decisions   
  * Similar org problems to Microsoft 

* Can this lead to job growth?

* Phase 2 (Henk)   
  * C++ to Rust Interop Initiative (funded by Google)  
    * Interop study group has been meeting regularly for the past 2-3 years.  
  * Collect the data, summarize it, decide on…  
    * How do we improve the situation  
    * Do we hand it off to other companies  
    * Can help define what we want to do in phase 2 \- need the data first

Set up phase 1

* Data collection  
* Open a CFP for short presentation 

Action items

- [ ] Date of next meeting January 19, 2026, 10am Eastern  
- [ ] Get a presenter   
- [ ] How (logistics) are we going to collect data  
- [ ] Work on survey questions \- Lori & Marco & Henk

