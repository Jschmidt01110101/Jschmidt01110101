# James Schmidt

**Co-Founder at TriSphere Apps LLC** · Unreal Engine 5 · C++ · Simulation and developer tools

I build games and the tools I use to test them. My favorite bugs are the ones a player can feel before anyone can explain them. A skateboard loses too much speed at a pavement joint. A crowd stalls at a curb. A street runs smoothly on foot and hitches when you drive through it.

## Selected engineering work

### Real-time simulation · Skateboarding and BMX

I built a riding prototype where wheel compound, surface contact and takeoff timing change the outcome of a run. To isolate the effect of grip, I keep wheel diameter fixed at 54 mm, change the compound and measure speed loss across the same joint. The softer wheels carry more speed over the seam but grip sooner in a slide.

The rider and a standalone C++17 test executable share the same simulation model. It runs at a fixed 120 Hz, so I can reproduce a sequence of inputs without launching Unreal. A replay lets me inspect the moments before contact. A repeatable rail approach makes it possible to compare a clean landing with a rear-truck catch by changing just the timing of the pop.

### Gameplay systems · Open-world survival

I work on vehicle movement, crowd behavior and world streaming in Unreal C++. One performance problem involved repeated searches for occupied vehicles. Moving that lookup to a single pass per horn update let the traffic system reuse the result.

For navigation regressions, I use small test scenes that separate a curb a character should climb from a gap or wall it should reject. For frame-time regressions, I compare the same route on foot and in a vehicle, then line up slow frames with asset requests.

## How I test a build

| Question | Evidence I look for |
| --- | --- |
| Did the simulation change? | C++ tests for contact, speed loss, recovery and line scoring |
| Does it still work in the engine? | Unreal automation tests for movement, clearance and crowd behavior |
| Can someone reproduce a hitch? | Source revision, content version, graphics settings and frame times by route segment |
| Are the assets ready to ship? | Python checks for scene structure and audio, plus PowerShell build scripts |

## Public code

[Task Manager](https://github.com/Jschmidt01110101/Task-Manager) · C# task management with priorities and due dates  
[Web portfolio](https://github.com/Jschmidt01110101/Portfolio-HTML-Java-Access) · Earlier HTML and CSS work

My current game projects are private. The engineering notes above describe the systems I work on and how I evaluate changes.
