# Abstract
This page demonstrates how to use Subject Oriented Programming (SOP) to design, build and use a house. The aim is to design or model software problems with SOP. The design model can be coded in any current Object-Oriented Programming language, such as Java or C++. Furthermore, this page also demonstrates how to use SOP to design algorithms. Note that some novel principles and ideas are used in this paper. If you read the basic principles of SOP in the home page these principles should be a bit familiar. 

# Designing, Building and Using a House
Let’s start with the usual: "house shelters occupant" code that should be very familiar by now:

`House.shelters(Occupant)`

We know that house shelters occupant from weather such as rain, snow, wind and cold. How does a house shelter? A house shelters with roof, walls and floor. Roof shields the weather from entering the house from the top. The walls shield the weather from entering the house from the sides and the Floor shields the weather from entering the house from the ground. The following block of SOP Code (SOPC) represents these.

`Roof.shields(Top)`

`Walls.shields(Sides)`

`Floor.shields(Ground)`

In addition these follow:

`Walls.sizes(Room)`

`Room.uses(Space)`

As you can see, we are exploring what a house is and how it does what it does. I am using the very basic syntax of SOP to design. There is no need for any diagrams or UML to design in SOP. SOP is the way to design software. I mean the way to design and code any type of system. It is a general-purpose design language that can produce implementable complete design and as well as actual working code for the software application being designed. SOP can help Software chief technology officers, consultants, engineers, developers and Architects to produce elegant software design. SOP can be used to design algorithms and data structures. Subject Oriented Programming Code (SOPC) produced by SOP are guaranteed to perform well when implemented in a programming language. This is the way to design and code high performance computer programs. In theory, SOPC (design) is maintainable, readable, robust, ideally error free, and most importantly will perform better than other conventional design methods in the same programming language. SOP is programming language agnostic, which means you can design with SOP and implement the code in any programming language of your choice. It goes without saying that SOPC is guaranteed to perform better than design diagrams produced by tools like Enterprise Architect/UML, etc. Observably, SOPC looks very much like OOP code in Java, so it can be coded directly into Java as well. 

Notice that `Walls` has two different methods in the code above. It will be resolved as later. The code above basically presents the beginning of the design process. Let’s design a house.

# Designing a House
In order to design a house in real life, a building architect is usually required. This means that Architecture or style of the house is very important for design. So, let’s start by saying Architect designs house. House consists of rooms. The result of the design is house design document. Meanwhile, the objective is a software design model of the content of house design. SOPC suffices as the software design model. So, let’s achieve just this objective. 

`Architect.designs(House): Design`

  `Architecture.styles(House): Design`

    `House.[Interior: Modern, Exterior: Gothic]`

  `Area.dimensions(House)`

    `House.[roomCount, length, width]`

  `Area.dimensions(Room)`

    `Room.[length, width]`

As shown above the house design is about styling and dimensioning of the house and rooms. Let’s add the capability to choose a bungalow, or a story house

`Architect.designs(House/Room): Design`

  `Architecture.styles(House): Design`

    `House.[Interior: Modern, Exterior: Gothic]`

  `Area.dimensions(House/Room)`

    `House.[length, width, roomCount]`

    `Room.[length, width]`

  `Structure.shapes(House)`

    `House.[Type: Bungalow/StoryHouse]`
  
Observe that (House/Room) means House or Room as objects or arguments. The Design in the (`Architect.designs(House/Room): Design`) is the return object from the ‘designs’ method. The square brackets in (`[Interior: Modern, Exterior: Gothic]`) represents an array of variables – Interior and Exterior, and Modern and Gothic are their values respectively. (`[length, width, roomCount]`) represents an array of variables without values. Notice also that House and room are dimensioned in same Area Subject. It is allowed in SOP, helps to reduce repetition where necessary. Observe that one can add or remove from the design as required and the resulting design will still be complete for the given purpose. Note that adding or removing features does not necessarily mean more code. It means that a different but simple complete design can be achieved.

# Building A House
In order to build a house, one needs a project that will implement the actual building of the design of the house. The project entails management of labour, resource, material procurement, etc. All of these are encapsulated in project. The SOPC from design of the house is also encapsulated in the Design. Building a house involves the actual laying of bricks to erect walls, which in turn shape rooms. and furnishing. 

`Project.builds(Design): House`

  `Design.lays(Bricks): Walls`

  `Walls.shape(Rooms): Building`

  `Building.isFurnishedBy(Project): House`

Nonetheless, this is enough to capture the essence or the purpose of the design. Notice also that I did not have to disambiguate Walls (internal and external), as the purpose of the design does not necessitate doing that just yet. The house has been built in SOP.

# Using the House 
The use of the house is explored from the perspective of the occupant. The occupant interacts with the house via the rooms and furnishings. Let’s say: Occupant uses the bedroom and makes his way to use the living or sitting room. Applying idea density in the form of dividing bedroom into bed and room seems a bit strange, but will surely stay well with the read in the course of this paper.  

`Occupant.uses(BedRoom)`

Literally splitting BedRoom in Bed and Room allows for the following code:

`Bed.relaxes(Occupant)`

`Room.fits(Bed)`

Let’s continue with the living/sitting room.  

`Occupant.uses(LivingRoom)`

`Occupant.uses(SittingRoom)`

There is no need for division on this occasion as sitting and room are separate words normally. They can be used separately, but ‘sitting’ does not lend itself well to the required subject. Therefore, a further exploration of the idea of sitting is necessary. However, this is not far-fetched, in most sitting rooms one can expect to see sofa for the idea of sitting to be fulfilled. This same process works for the use of living room too. The following code applies.

`Sofa.relaxes(Occupant)`

`Room.fits(Sofa)`

Similarly, the following SOPC should feel intuitive enough for the reader to understand.


`Occupant.uses(DinningRoom)`

`DinningTable.dines(Occupant)`

`Room.fits(DinningTable)`


`Occupant.uses(Kitchen)`

`Occupant.uses(Cooker)`

`Room.fits(Cooker)`

`Cooker.serves(Occupant)`


`Occupant.uses(BathRoom)`

`Bath.washes(Occupant)`

`Shower.washes(Occupant)`

`Room.fits(Shower)`

`Room.fits(Bath)` 

The apparent fluency in coding the dinning, kitchen and bathroom was powered idea density as it is glossed over gently by the application of division on English word. 
Furthermore, notice that Occupant uses bedroom, sitting room, Kitchen, bathroom quite a lot. This will undoubtedly make ‘uses’ method complicated and clunky. This seems like a design smell. In order to deal with this, the prefix of each room (Bedroom, SittingRoom, etc.) needs to be removed so that the main furnishing of each room defines the room. 

`Occupant.uses(Room)`

`Bed.relaxes(Occupant)`

`Room.fits(Bed)`

Swapping the subject (Occupant) with the object (Room) automatically removes the responsibilities of ‘uses’ method from the Occupant and puts them on the Room.

`Room.uses(Occupant)`

`Bed.relaxes(Occupant)`

`Room.fits(Bed)`

Clearly room does not use occupant, but it accommodates occupant. Therefore, let’s change ‘uses’ to ‘accommodates’ and occupant to Person for simplicity

`Room.accommodates(Person)`

  `Bed.relaxes(Person)`

  `Room.fits(Bed)`

‘accommodates’ is much more focused than ‘uses’ and is expected to produce much simpler code. This is idea density resolving responsibility issues in the design. Notice the indentation that effectively says that ‘Bed’ is a member of Room. The last line of code states the obvious that is already captured by the second line. Therefore, the last line should be removed.

`Room.accommodates(Person)`

  `Bed.relaxes(Person)`


Now, let’s explore this: (`Bed.relaxes(Person)`). When ‘Person’ relaxes in bed, the bed supports the torso, the bottom and the legs. Therefore, bed is a piece of furniture that does all these three things. On the other hand, Sofa also ‘relaxes’ too. The difference is that sofa typically relaxes the torso and the bottom. However, lazy boy sofa relaxes the torso, bottom and the legs. Furthermore, each chair in the dinning relaxes the torso from the bottom. Some chairs can have footrest, which means that dinning chair can relax torso, bottom and legs too. For now, let’s select the properties that have been identified as common among the three pieces of furniture, which are furniture support for torso and bottom only. The following code represents the exploration.

`Room.accommodates(Person)`

  `Bed.relaxes(Person)`

    `Furniture.supports(Person)`

      `‘Basically, supports person’s torso and bottom’`

This demonstrate how to generalize at the lowest level of detail. It is clearly enabled by idea density. Notice that furniture is a member of bed. This is inheritance by composition – the best way to do inheritance, which is carved out of objects by common identity. In order words bed is a piece of furniture that can support person, more specifically a person’s torso and bottom. 
I know this looks like JavaScript indentation that no one likes. But it makes things clear as long as you keep it to only three levels, which is the standard in SOP. Alternatively, the code can be aligned as follows:

`Room.accommodates(Person)`

`Bed.relaxes(Person)`

`Furniture.supports(Person)`

  `‘Basically, supports person’s torso and bottom’`

The two communicates the same things only that the structures are different. This is refactoring as in test driving development (TDD). The structure of code was changed without changing the functionality of the code – the meaning of refactoring. Observe, also that person using the room, and bed does not have any functionality about the room, bed and furniture. This is a better design. Similar changes are made to bath, sitting, and dining rooms. 

`Room.accommodates(Person)`

`Sofa.relaxes(Person)`

`Furniture.supports(Person)`

  `‘Basically, supports person’s torso and bottom’`

`Room.accommodates(Person)`

`Dining.entertains(Person, Food)`

`Furniture.support(Person)`

  `‘Basically, supports person’s torso and bottom’`

`Room.accommodates(Person)`

`Bath.washes(Person)`

`Shower.washes(Person)`


Observe that the dining has two objects, which are basically two arguments. Dining entertains person with food. When person enters a room, they enter for a purpose. For example. I enter the bedroom to lie in the bed, I enter the dining to eat food. As I enter these rooms I entered as person. There is no indication of what I entered with, I could have entered naked or with item(s), etc. These details are not mentioned because it is not relevant to the purpose of the design so far. Let’s go back to dining. I can enter the dining as the master of the house to eat and a servant enters to serve food in the dining, so both are persons. Therefore, servant and master are all persons, but they capture different things or connotations. So, I can reconcile these ideas about entering a room into a denser form, which is still person. This explains why (`Room.accommodates(Person)`) still takes only one object (Person) and suddenly there is Food in (Dining.entertains(Person, Food)) as another object or argument. Reiterating, servant entering the dinning explains the food. At this level of design, there is no need to detail Person any further.

`Room.accommodates(Person)`

`Dining.entertains(Person, Food)`

`Furniture.support(Person)`

  `‘Basically, supports person’s torso and bottom’`

Let’s consider the sitting room.


`Room.accommodates(Person)`

`Sofa.relaxes(Person)`

`Furniture.supports(Person)`

  `‘Basically, supports person’s torso and bottom’`

Further generalization focuses on Sofa. Sofa is a type of furniture that provides seaters for Person. But one can put a book on a sofa seat, and it will be a genuine good or proper use of sofa. This means that I can relate to sofa as just a surface in this context. In a nutshell Surface supports Person. Replacing sofa with Surface results in the following code. 

`Room.accommodates(Person)`

  `Surface.supports(Person)`

This is looking like a thing of beauty. This is room generalized and so are the main pieces of furniture that define each room such as bed, sofa and chair. The two behaviours: accommodates and supports can be coded in any programming language like Java, C++, etc. This demonstrates excellent Subject or Object encapsulation. It goes without saying this code is naturally readable, understandable and maintainable. The probability of introduction of errors in the code has been reduced drastically – not eliminated yet as it also depends on the implementation of the methods. There are clearly no too many objects created in order to achieve one behaviour - one method per object. There is one level of stack trace if one wants to starting gauging performance from that angle. Normally good SOPC delivers a maximum of three levels of stack traces. This SOPC is undoubtedly reusable and composable.

The true power of SOP is in designing behaviours: algorithms. Let’s consider designing the methods in SOP, having ensured that each Subject (Room and Surface) has exactly one behaviour. In every room Person can enter and as well leave the room. Let’s capture this by IN/OUT flag. Since we are working on sitting room let’s say person enters the room to sit. If the seats are occupied, person stands. Therefore, person in the room can either be standing or sitting. 
Let’s explore accommodates method. Person enters the room. Their entrance gets registered. Person sits on sofa. Now the sofa is occupied. 

`Room.accommodates(Person, IN/OUT)`

  `Registers(Person{John}, cursor{0}, Person[John])`

  `Gets(cursor{0}, status[SIT,STAND]): status{SIT}`

  `Surface.supports(cursor{0}, status{SIT})`

    `Registers(status{SIT}, cursor{0}, Capacity[SIT])`


In each pair of curly braces is the value of the associated variable. The block brackets still represent array.
Second person enters the room. Their entrance gets registered. The seat is already occupied, then he stands. Person stands on the floor. The floor qualifies as surface as well. 

`Room.accommodates(Person, IN/OUT)`

  `Registers(Person{James}, cursor{1}, Person[John, James])`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `Surface.supports(cursor{1}, status{STAND})`

    `Registers(status{STAND}, cursor{1}, Capacity[SIT,STAND])`


Assuming, the room is full means that Person can start leaving the room, since more persons cannot enter. Notice that any of the persons can leave the room any order, but let’s say the person standing leaves first to simplify things.

`Room.accommodates(Person, IN/OUT)`

  `Registers(Person{James}, cursor{1}, Person[John,James]) |deletes(Person{James},cursor{1},Person[John])`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}|Same code`

  `Surface.supports(cursor{1}, status{STAND})|Same code`

    `Registers(status{STAND}, cursor{1}, Capacity[SIT,STAND])|deletes(status{STAND},cursor{1},Capacity[SIT])`


Now the code for person leaving the room have been place alongside the entering code. The code shows that Person gets registered when entering and gets deleted when leaving the room. This means that ‘registers’ creates and deletes basically deletes. They both can be generalized to ‘updates’. Same code for ‘Gets’ and ‘supports’ respectively, which means code symmetry. Therefore, they are generalized to the same code. Inside Surface is another ‘registers’ alongside another ‘deletes’. They are similarly generalized to ‘updates’.


`Room.accommodates(Person, IN/OUT)`

  `updates(Person{James}, cursor{1}, Person[John,James], FWD/BWD)`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `Surface.supports(cursor{1}, status{STAND})`

    `updates(status{STAND}, cursor{1}, Capacity[SIT,STAND], FWD/BWD)`


The generalization of ‘registers’ and ‘deletes’ to ‘updates’ needs a way to whether the cursor is moving backword or forward, hence the flags(FWD/BWD). This essentially means that forward move is entering, and backward move is leaving. Let’s explore what ‘updates’ really means.

`Room.accommodates(Person, IN/OUT)`

  `updates(Person{James}, cursor{1}, Person[John,James], FWD/BWD)`

    `put(Person{James}, cursor{0}, Person[John],FWD)|put(Person{}, cursor{1}, Person[John], BWD)`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `Surface.supports(cursor{1}, status{STAND})`

    `updates(status{STAND}, cursor{1}, Capacity[SIT,STAND], FWD/BWD)`

      `put(status{STAND}, cursor{0},Capacity[SIT],FWD)|put(status{}, cursor{1}, Capacity[SIT],BWD)`


Observe, the ‘put’ that creates, actually puts a value in the array, then moves forward (FWD). The ‘put’ that deletes puts nothing in the array, then moves backword (BWD). Let’s clarify what’s going on in the update code really, which will enable generalization. Note that moving cursor forward means (`cursor + 1`) and backword means (`cursor - 1`)

`IN:  put(Person{James}, cursor{0}), cursor = cursor + 1 FWD`

`OUT: put(Person{},      cursor{1}), cursor = cursor – 1 BWD`

These illustrates that whether creating or deleting the cursor is always moved afterwards. This means that the code for moving the cursor can be called (move(cursor,FWD/BWD)) and ‘put’ remains as it is. The same thing can be achieved mathematically, by adding IN and OUT as a way of generalizing them. 

 ` put({James}), cursor = cursor + 1 FWD`

`+ put({ })    , cursor = cursor – 1 BWD`

`----------------------------------------------------------------------------`

  `put({James}), cursor = cursor     move(FWD/BWD)`


Adding `put + put  = put` (common identity), same as `cursor + cursor = cursor` (common identity), `1 – 1 = 0` and `FWD + BWD =` function that can move the cursor forward or backward as required, which is `move(FWD/BWD)`. Therefore the code looks like the following:

`Room.accommodates(Person, IN/OUT)`

  `updates(Person{James}, cursor{1}, Person[John,James], FWD/BWD)`

    `put(Person{James}, cursor, Person[John])`

    `move(cursor, FWD/BWD)`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `Surface.supports(cursor{1}, status{STAND})`

    `updates(status{STAND}, cursor{1}, Capacity[SIT,STAND], FWD/BWD)`

      `put(status{STAND}, cursor,Capacity[SIT])`

      `move(cursor,FWD/BWD)`


Observe the ‘gets’ and the ‘put’ inside the Surface. The ‘gets’ gets a flag (SIT or STAND) and puts it in Capacity array. The effect of leaving can be achieved if the flag (SIT or STAND) is returned to the status array, but when that happens the seat or standing spot is vacant, so it can always be replaced by another flag(VACANT). This mean an introduction of VACANT flag and pulling the ‘put’ in the surface to room near ‘gets’. Therefore, status and capacity array are no longer needed in the ‘supports’ method. The code looks like the following:

`Room.accommodates(Person, IN/OUT)`

  `updates(Person{James}, cursor{1}, Person[John,James], FWD/BWD)`

    `put(Person{James}, cursor, Person[John])`

    `move(cursor, FWD/BWD)`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `put(status{STAND}, cursor, Capacity[SIT,VACANT])`

  `Surface.supports(cursor{1})`

    `updates(cursor, FWD/BWD)`

      `move(cursor,FWD/BWD)`

 
Since leaving the room is handled by ‘gets’ and ‘put’ in status and capacity arrays, then there is no need to delete person anymore. In fact, there is no need to keep track of person in the room since the ‘gets’ and ‘put’ in status and capacity arrays also tracks sitting and standing flags that clearly indicates person is in the room. Therefore the ‘updates’ on person array will be removed entirely. The ‘updates’ in the ‘supports’ method looks exactly like move, so that will be removed. The following code results.

`Room.accommodates(IN/OUT)`

  `Gets(cursor{1}, status[SIT,STAND]): status{STAND}`

  `put(status{STAND}, cursor, Capacity[SIT,VACANT])`

  `Surface.supports(cursor{1})`

      `move(cursor, FWD/BWD)`



The code looks a lot cleaner. However, there is clearly no need for Surface support anymore, but the move in it can be pulled up. The surface subject will be removed. Observe the ‘gets’ and ‘put’ carefully, can you see some swapping going on? Let’s setup the code to see it clearly.

`Room.accommodates(IN/OUT)`

  `Gets(cursor{0}, status[VACANT,STAND]): status{SIT}`

  `put(status{SIT}, cursor{0}, Capacity[SIT,VACANT])`

  `move(cursor{0}, FWD/BWD)`


This make swapping a little more obvious. Now, let’s replace the ‘gets’ and ‘put’ with a ‘swap’. Let’s also replace status and capacity arrays with In[] and Out[] arrays.

`Room.accommodates(IN/OUT)`

  `swap(In[SIT,VACANT], Out[VACANT,STAND], cursor)`

  `move(cursor, FWD/BWD)`


Let’s manage the invariant of the ‘accommodates’ method so that person cannot enter the room if the room is full and no one calls the method with invalid argument. Let’s call the array of flags that allows access to the room Services = [SIT, STAND]. This size of the services array must always be equal to each size of In[] and Out[] for the invariant to be managed correctly outside the room. Once this services array is in place then one can enter the room and choose to stand or sit, as long as there is vacancy, which is one of the things the services ensures. As a result of this flexibility, there is no more need for the ‘move’, therefore, will be removed.

`Room.accommodates(Services)`

  `Cursor = Services.pos`

  `swap(In[SIT,VACANT], Out[VACANT,STAND], cursor)`

or

`Room.accommodates(Services)`

  `swap(In[SIT,VACANT], Out[VACANT,STAND], Services.pos)`


Now, this is truly elegant. It is readable and will surely perform really well. By the way the Services should be immutable.
