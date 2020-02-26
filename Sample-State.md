```
{
  entities: {
    userProfiles: {
      1: {
        id: 1,
        userId: 1,
        firstName: "John",
        lastName: "Doe",
        bio: "Seeking employment as a software engineer",
        primaryRole: "Software Engineering",
        location: "San Francisco, CA",
        about: "Relatively recent college graduate & coding enthusiast",
        achievements: "Minimus cum laude, captain of chess team",
        skills: "Ruby and JavaScript",
      }
    },
    userProfileExperiences: {
      11: {
        id: 11,
        userProfileId: 4,
        companyRole: "Senior Software Engineer",        
        companyName: "Bluebird",        
      }
    },
    userProfileProjects: {
      10: {
        id: 10,
        userProfileId: 7,
        projectTitle: "Fullstack Project",
        projectLink: "example.com/examples/123",
      }
    },
    userProfileEducations: {
      24: {
        id: 24,
        userProfileId: 14,
        schoolName: "UC Berkeley",
        graduationYear: 2017,
        degreeType: "PhD",
        major: "Liberal Arts",
        gpa: "1.9",
        achievements: "D1 a cappella team"
      }
    },
    companyProfiles: {
      31: {
        id: 31,
        ownerId: 23,
        companyName: "McKinsey & Company",
        tagline: "THE Firm",
        overview: "Exchange mediocre pay for a lifetime of nepotism",
        culture: "Sell your soul and find out",
        amountRaised: 0,
        totalRounds: 0,
        investors: "N/A",
      }
    },
    companyEmployees: {
      4: {
        id: 4,
        employeeId: 17,
        companyId: 5
      }
    },
    jobs: {
      72: {
        id: 31,
        ownerId: 42,
        companyId: 53,
        description: "Entry-level software engineering role",
        location: "Miami, FL",
        jobType: "Full-Time",
        salary: 500,
        currencyType: "Bitcoins,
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
    },
    icos: {
      20: {
        id: 20,
        ownerId: 8,
        companyId: 12,
        tokenName: "Dogecoin",
        description: "Great investment guaranteed 10x return",
        icoLink: "coolcoins.com/dogecoin",
        whitepaperLink: "coolwhitepapers.com/72",
        coinsOffered: 1000000,
        totalCoins: 5000000,
        startDate: 10/10/2020,
        endDate: 11/11/2020
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    form: ["Input field cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```