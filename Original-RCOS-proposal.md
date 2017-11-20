I originally proposed this project as an [RPI RCOS](https://rcos.io/) project, so I've included the original text here for archival purposes. The ideas here may be inaccurate or incomplete.

------------------

Noise
=====

A messaging app for the end of the world.

Noise<sup>1</sup> aims to be a truly off-the-grid messaging app that promotes free speech by making surveillance and censorship impossible. Potential uses include:

* Sending ordinary messages to your ordinary friends.
* Communicating on a cruise ship, at a concert, during a natural disaster, in China, or other situations with limited or no Internet access.
* Posting announcements that can't be taken down by Public Safety, your ISP, or your government.
* Anonymously organizing a protest or whistleblowing.

This project is very early in development and could use a couple of RCOS students to help make it a reality for credit, just for fun, or for fun and profit (as **$1200** in RCOS wages).

*Contact <albert@albertarmea.com><sup>2</sup> if you're interested!*

What's wrong with chat today
----------------------------

On traditional chat platforms, mobile devices connect over the Internet to a central server which is responsible for relaying messages to their destinations. Typically, this server is also capable of reading these messages (and can therefore forward them to the relevant government authorities). Some services, like [Wire](https://wire.com) and [Signal](https://whispersystems.org), use no-logging policies and end-to-end encryption to prevent this kind of snooping. However, their central servers could go down or Internet service providers could block access to them.

[FireChat](https://www.opengarden.com/firechat.html) implements a mobile peer-to-peer mesh network to bypass the need for a traditional Internet- and server-based architecture. However, it is closed source, so users can't independently verify the quality of its private message encryption.<sup>3</sup>

How Noise will fix this
-----------------------

Noise aims to combine the best of these ideas into a single Android app. At the minimum, I would like Noise to:

* Implement a mobile, [delay-tolerant](https://en.wikipedia.org/wiki/Delay-tolerant_networking) mesh network for message transmission over local radios that don't require manual pairing, like Bluetooth LE, Wi-Fi Direct, and ultrasound.
* Use a proven end-to-end encryption implementation to protect private messages. I'm currently eyeing the [reference implementation](https://github.com/whispersystems/libsignal-protocol-java) of the [Signal Protocol](https://en.wikipedia.org/wiki/Signal_Protocol).
* Be fully open source so that its security is independently auditable.

As stretch goals, I would like Noise to:

* Have a public local message board.
* Provide generic asynchronous communication over a public API for other apps to use.
* Have an *optional* Internet-based service (yeah, I know) to speed up message delivery over long distances. The need for this service should decrease as the number of Noise users increases.
* Be able to distribute *itself* to new users in the absence of an Internet connection and the Google Play Store.
* Also be an iOS app.

What needs work
---------------

Currently, I don't have very much implemented. I plan on hacking together basic messaging and syncing over Bluetooth over the next few days. Once that's done, there's still plenty of work left:

* Basic key sharing in person using QR codes or some other form of out-of-band messages on other trusted protocols.
* Hooking up the Signal encryption library to protect messages.
* Implementing attachments.
* Using Wi-Fi Direct to increase peer-to-peer bandwidth so that large messages are more likely to be delivered.

Implementation aside, I also have a few algorithm problems I have yet to come up with a good solution for:

* Key distribution: It is not practical to expect every Noise user to meet every other user in person to exchange keys, and a central service for key distribution is just another single point of failure. Something like PGP's [web of trust](https://en.wikipedia.org/wiki/Web_of_trust) may be useful here but I haven't fully evaluated it yet.
* Preventing denial of service attacks: Because Noise does not maintain a list of allowed senders by design, it is possible for someone to flood the network with garbage messages. We will need to take care to block this kind of DoS attack without breaking valid but stressful scenarios, like walking into an international airport full of Noise users from around the world.
* Battery-efficient syncing: Smartphones have short enough battery lives as it stands. We will need to find a way to balance forwarding a message to enough phones for a high probability of delivery without excessively drainng the battery.<sup>4</sup>

Additionally, because actually stress-testing the network will require a ton of users, I'd like to have a simulation to test our syncing and load balancing algorithms. As a stretch goal, this simulation will consider virtual phones moving as if they were carried by people plausibly walking, driving, flying, etc. through a real-world map.

Where you come in
-----------------

I believe that RCOS projects should primarily be learning experiences that happen to produce working software. As such, I have no strict requirements other than basic programming ability and an open mind. I will do my best to help you learn the skills you need both as a Noise developer and in the real world, whether that means providing reading material, one-on-one chats, or just space to do your own thing. I look forward to listening to your expertise in areas I am relatively new to, like Android development, software security, and anything else that comes up.

### Suggested reading

* [Epidemic Routing for Partially-Connected Ad Hoc Networks](http://issg.cs.duke.edu/epidemic/epidemic.pdf)
* [MaxProp: Routing for Vehicle-Based Disruption-Tolerant Networks](http://www.briangallagher.net/pubs/burgess-infocom-2006.pdf)
* [Impact of Human Mobility on Opportunistic Forwarding Algorithms](https://www.cl.cam.ac.uk/~jac22/camhor/RealMobilityTMC.pdf)
* [Android Wireless Issues](http://thaliproject.org/androidWirelessIssues/) (Actually, their entire blog is super useful for building a mobile mesh network. As promising as the Thali project looks, they don't aim to provide message relaying, their implementation is apparently super slow at discovering peers, and their library has a bunch of really weird dependencies - Cordova, Node.js?!)

--------------------------

1. The name is a work in progress. I'm open to suggestions.
2. Do you use [PGP](https://en.wikipedia.org/wiki/Pretty_Good_Privacy)? [Grab my public key on Keybase.](https://keybase.io/aarmea)
3. FireChat's website had an invalid TLS certificate until fairly recently, which hints at poor security in the app. Additionally, while they claim to have an ["open" SDK they call MeshKit](https://www.opengarden.com/meshkit.html) for others to use their mesh network, it's still closed source and they only offer it to large organizations.
4. In my experience with FireChat, some photos never sent after four hours of being no more than five feet from their destination and the battery drained 60% on both devices in that time.