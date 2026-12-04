<template>
    <CaseStudyLayout>
        <div class="page-spacer">
            <Section heroTitle="" sectionTitle="MegaBattles: Making Gaming Easier" :src="heroEsports" />
            <Overview label="01 — Project overview" title="One place to find tournaments" about="Gamers are frustrated by attempting to navigate & find tournaments"
                description="Our goal was to focus on creating a space that allowed gamers to find local/global tournaments, be able to sign up, and also view general information about games all in one place"
                descriptionTwo="My role: I ran the competitive analysis and user survey, synthesized the results in Miro, and interviewed current and former esports players. I built the journey map and user flow, A/B tested tournament card designs and navigation, led the UI design (dark and light themes, mobile), and then coded and deployed the responsive site myself."
                role="UX Research, UI Design, Interaction Design, Prototyping" date="August 24th, 2022" team="Kyle Hatch, Stetson Strokes, Christian Weidle"
                tools="Figma, Miro, Adobe CC, Github, Netlify, VSC, Trello"
                problem="As young gamers look to start making money doing what they love they are faced with the difficult task of navigating tournaments. There are hidden fees, large skill gaps and limited prize pools that cause stress and confusion for young gamers."
                solution="Create an easy-to-use tournament website for all types of gamers"
                outcome="Taken from research to user-tested, high-fidelity designs, then built and hosted as a responsive site that works on mobile, tablet, and desktop.">
                <ProjectLinks :links="links" />
            </Overview>

            <SectionBreak number="02" label="User research" title="Gamers juggled too many sites" />

            <Section sectionTitle="Industry Analysis"
                contentOne="The gaming industry is ever-booming, and more people than ever are interested in exploring Esports"
                contentTwo="...it's estimated that the number of those who play games via PC, consoles, tablets, and smartphones will surpass 3 billion this year and amount to 3.32 billion by 2024 - Marketer, Newzoo" />

            <Section isColumn compact sectionTitle="Surveys" showImage :src2="esportsSurvey" contentOne="We did an online survey using Google Forms to get a better understanding of the industry and common frustrations" />

            <Section showDot isColumn compact showImage sectionTitle="Sorting our data"
                contentOne="We started out exploring competitors that offer similar services to find out what users liked/disliked, and what they wished was available. I conducted a survey, grouped & sorted the data, and prioritized tasks that would be the most impactful" contentTwo="I took all of our responses to our survey, and created sticky notes in Miro so we could get a better visual and start learning from our data"
                :src2="esportsData" />

                <Section showDot sectionTitle="Key Insights from Surveys" contentOne="Users were frustrated when looking for local tournaments, registering, and hosting" contentTwo="Users were using multiple websites when searching for a tournament" contentThree="A lot of websites didn't feel safe to use"/>

                <Section showDot isColumn compact showImage :src2="featureBrainstorm" sectionTitle="I Wish, I Like, What If"
                    contentOne="We ran a feature brainstorm to capture what gamers wished for, what they liked about existing sites, and what could make ours stand out"
                    contentTwo="Gamers wished they could quickly join tournaments from an app and pool money for prize pools. They liked specific filters, prize money, tournament brackets, stats, and leaderboards"
                    contentThree="Our ‘what if’ ideas included partnering with Twitch, seeing everyone’s stats, and earning currency to buy real gaming products" />

                <Section isColumn compact showImage :src2="featurePrio" sectionTitle="Feature Prioritization" contentOne="We put our data into a feature prioritization matrix, and started working out what was most important. This helped us see what was missing, and what would help users the most" />


            <Section showImage isColumn compact :src2="userInsight" sectionTitle="User Insight"
                contentOne="After gathering quantitative results from our survey, we interviewed a mixed bag of gamers, some former and current Esports players. They provided further insights about their opinions on Esports and on competitive gaming" />

            <Section showImage isColumn compact :src2="esportsPersona" sectionTitle="User Persona" contentOne="Our user persona focuses on a young gamer that is looking to get his name out there in the gaming community. He is an 18 year old with a lot of excitement about joining local tournaments. He doesn't have very much experience with the local gaming community, and is unsure of where to start" />

            <SectionBreak number="03" label="Definition & ideation" title="Mapping the path to sign-up" />

            <Section showDot isColumn compact showImage :src2="journeyMap" sectionTitle="User Journey Map"
                contentOne="Tyler wants to register for a local Super Smash Brothers tournament. He would prefer a tournament with a prize pool and wonders if there are any available this month"
                contentTwo="After gathering our research and learning more about our users, we then put together a journey map of a typical user’s experience from the moment they come to our website, to when they register for a tournament. This was a great way to walk in the user’s shoes and empathize with their emotional states during their journey"
                contentThree="Tyler initially is very excited to see the local tournaments and to sign up, he begins by searching online, but starts to feel overwhelmed. He then finds MegaBattles, searches for local Super Smash Brothers tournaments, and is easily able to find just what he's looking for. Tyler finishes his experience on the website feeling relieved, but knows he needs to go practice!" />

            <Section showImage isColumn compact :src2="userFlow" sectionTitle="User Flow"
                contentOne="The user flow focuses on the key feature of the website, and what we found was lacking in others, registering for a tournament " />

            <SectionBreak number="04" label="Develop phase" title="From A/B tests to a live site" />
            <Section showImage :src2="esportsLowfi" sectionTitle="Low-Fidelity"
                contentOne="We sketched out some designs in Figma and played around with the layout of the cards, navigation and footer. Our main goal here was to make sure we include the most important information on the face of the card, so users won't have to search deeper to find what they need. I wanted to make sure that the flow to search, register, and view tournaments was easily accessible for our users" />
            <Section isColumn showImage :src2="esportsAB" sectionTitle="User Testing"
                contentOne="Before we went into high-fidelity, we wanted to test our app with our users to make sure the flow and design made sense. Our tests found that navigating throughout the app was pretty straightforward, so we focused our user testing on refining the tournament cards, this included the design of the cards, placement of buttons, and what information was most important to keep included on the cards." />
            <Section isColumn showImage :src2="esportsAB2" sectionTitle="" contentOne="We also focused on refining our nav and drop-down menus. We wanted to further simplify the process of finding games and tournaments.
    The Leaderboards section was added to give gamers more reasons to use our services and compete" />
            <Section showDot showImage isColumn :src2="esportsHifi" sectionTitle="High-Fidelity"
                contentOne="High-fidelity designs showing our homepage, current tournaments page, and the light/dark mode along with the mobile version of the app"
                contentTwo="I also built out this design in code, and hosted it online. While programming this website I kept Responsive Web Design in mind, so it's accessible on mobile, tablet, and desktop"
                contentThree="I wanted to keep the user base in mind when it came to deciding our color theme. Because the majority of gamers use dark theme on everything, I decided to keep that as the default, but still have vibrant colors that pop to evoke feelings of energy and excitement when hosting/joining a tournament" />
            <!-- <Section showImage isColumn :src2="esportsAllDevices" sectionTitle="" contentOne="" /> -->

            <div class="even-columns centered">
                <div><img id="esports-gif" data-zoomable tabindex="0" loading="lazy" decoding="async" :src="esportsGif" alt="megabattles gif"></div>
                <div><img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="esportsAllDevices" alt="megabattles all devices"></div>
            </div>

            <SectionBreak number="05" label="Final thoughts" title="What's next for MegaBattles" />
            <Section isColumn showDot showImage sectionTitle="Future Iterations"
                contentOne="Add a larger selection of games, more filters, and ways to set up prize pools"
                contentTwo="Include a ranking system with the leaderboard"
                contentThree="Create your own tournaments and invite friends for free"
                contentFour="Premium features for paying members, such as unlimited tournament creation, hosting, prize pools etc" />

            <Section isColumn showDot showImage sectionTitle="What I learned"
                contentOne="There is a large market for this type of website, and a lot of potential to create an 'all in one' tournament website so users don't feel frustrated"
                contentTwo="This project was really fun to work on, I had a lot of creative freedom and it was so much fun creating a new product instead of doing a redesign. I lead the way in designing the UI, and writing the code for the website" />

        </div>
    </CaseStudyLayout>
</template>

<script>
import Section from '../components/Section.vue';
import SectionBreak from '../components/SectionBreak.vue';
import Overview from '../components/Overview.vue';
import CaseStudyLayout from '../components/CaseStudyLayout.vue';
import ProjectLinks from '../components/ProjectLinks.vue';

import userInsight from '../assets/images/esports/esports-userinsight.webp'
import userFlow from '../assets/images/esports/esports-userflow.webp'
import heroEsports from '../assets/images/esports/esports-hero.webp';
import esportsData from '../assets/images/esports/esports-data.webp';
import esportsSurvey from '../assets/images/esports/esports-survey.webp';
import esportsPersona from '../assets/images/esports/esports-persona.webp';
import esportsHifi from '../assets/images/esports/esports-hifi.webp';
import esportsLowfi from '../assets/images/esports/esports-lowfi.webp';
import esportsGif from '../assets/images/esports/esports-gif.webp';
import esportsMacbook from '../assets/images/esports/esports-macbook.webp';
import esportsAllDevices from '../assets/images/esports/esports-alldevices.webp';
import esportsAB from '../assets/images/esports/esports-ab.webp';
import esportsAB2 from '../assets/images/esports/esports-ab2.webp';
import featureBrainstorm from '../assets/images/esports/feature-brainstorm.webp';
import featurePrio from '../assets/images/esports/feature-prioritization.webp';
import journeyMap from '../assets/images/esports/journey-map.webp';

export default {
    data() {
        return {
            links: [
                { href: 'https://zesty-sunburst-7adc10.netlify.app/', label: 'View MegaBattles', icon: 'up-right-from-square', primary: true },
                { href: 'https://github.com/Relofr/esports-vite', label: 'GitHub', iconFab: 'github' }
            ]
        }
    },
    setup: () => {
        return { heroEsports, featureBrainstorm, featurePrio, journeyMap, esportsData, esportsSurvey, userInsight, esportsPersona, userFlow, esportsLowfi, esportsHifi, esportsAB, esportsAB2, esportsGif, esportsAllDevices, esportsMacbook };
    },
    components: { CaseStudyLayout, Section, SectionBreak, Overview, ProjectLinks }
}
</script>

<style>
#esports-gif {
    border-radius: 12%;
    max-width: 50%;
    height: auto;
    background-color: transparent;
}

.centered {
    align-items: center;
}
</style>