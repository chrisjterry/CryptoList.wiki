```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: jdoe@aa.io,
        name: "John Doe",
        companyName: null,
        companyId: null,
      }
    },
    profiles: {
      1: {
        id: 1,
        userId: 1,
        name: "John Doe",
        bio: "Seeking employment as a software engineer",
        role: "Software Engineering",
        location: "San Francisco, CA",
        about: "Relatively recent college graduate & coding enthusiast",
        achievements: "Minimus cum laude, captain of chess team",
        skills: "Ruby and JavaScript",
      }
    },
    profileExperiences: {
      11: {
        id: 11,
        profileId: 4,
        companyRole: "Senior Software Engineer",        
        companyName: "Bluebird",        
      }
    },
    profileProjects: {
      10: {
        id: 10,
        profileId: 7,
        projectTitle: "Fullstack Project",
        projectLink: "example.com/examples/123",
      }
    },
    profileEducations: {
      24: {
        id: 24,
        profileId: 14,
        schoolName: "UC Berkeley",
        graduationYear: 2017,
      }
    },
    companies: {
      31: {
        id: 31,
        ownerId: 23,
        companyName: "Houlihan Lokey",
        website: "hl.com",
        location: "Los Angeles, CA",
        headcount: 2600,
        tagline: "Crummy deals, crummy culture",
        overview: "Allegedly a lifestyle bank, that is if you're a masochist",
        culture: "Sell your soul and find out",
        amountRaised: 0,
        totalRounds: 0,
        valuation: 0,
      }
    },
    companyEmployees: {
      4: {
        id: 4,
        employeeId: 17,
        companyId: 5
      }
    },
    companyPerks: {
      7: {
        id: 7,
        perkDescription: 'Free lunches on Fridays',
        companyId: 19
      }
    },
    companyInvestors: {
      29: {
        id: 29,
        investorName: 'Silversmith Capital',
        companyId: 3
      }
    },
    jobs: {
      72: {
        id: 31,
        ownerId: 42,
        companyId: 53,
        jobTitle: "Web Developer",
        description: "Entry-level software engineering role",
        location: "Miami, FL",
        jobType: "Full-Time",
        salary: 500,
        currency: "Bitcoin",
        yearsExperience: 4,
      }
    },
    applications: {
      67: {
        id: 67,
        applicantId: 45,
        jobId: 39,
        note: "Please hire me I haven't eaten in weeks",
        resumeLink: "cool.com/cool-resumes/9",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    form: ["Input field cannot be blank"],
  },
  session: { id: 25 }
}
```