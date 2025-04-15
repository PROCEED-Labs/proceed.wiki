The MS has a functionality to read in a seed file and write the data about a Space(s) into the DB at startup if the Space(s) does not exist. 

The seed file is located in the file `/src/management-system-v2/seed-db-with-spaces.config.ts`. The data is written at startup of the MS. The seed file looks like the example in the following code:

```JS
export interface SeedDbWithSpaces {
  /** Name of User */
  spaces: Array<
    | {
        /** Type of Space, mandatory, Personal Spaces also create user accounts, Organizational Spaces have permission management */
        type: 'Organization';
        /** Name of Space, must be unique */
        spaceName: string;
        /** Description of Space */
        description: string;
        /** Contact Phone Number of Space Responsible */
        contactPhoneNumber?: string;
        /** Contact Email of Space Responsible */
        contactEmail?: string;
        /** Logo of Space shown instead of the PROCEED logo in the left top corner. Put file into folder src/management-system-v2/public/ */
        spaceLogo?: string;
        /** Owners of the Space. Contains the tempId's of Personal Spaces. */
        owners: number[];
        /** Settings of the Space */
        settings?: object;
        /** Members of the Space */
        members?: number[];
        /** Roles of the Space. Still TODO */
        roles: object[];
        /** Defines the Roles each  Members has in the Space. Still TODO */
        roleMembers: object;
      }
    | {
        /** Type of Space */
        type: 'Personal';
        /** Temporary ID of Space, necessary to link organizational spaces with users in the seed file, is not written in the DB -> internally, a unique ID is created by MS  */
        tempId: number;
        /** First Name of the User */
        firstName: string;
        /** Last Name of the User */
        lastName: string;
        /** Username of the User. Must be unique */
        username: string;
        /** Initial Password of the User. */
        initialPassword?: string;
        /** Email of the User. Must be unique */
        email?: string;
        /** Phone Number of the User */
        phoneNumber?: string;
        /** Path to the Profile Image of the User. Put file into folder src/management-system-v2/public/ */
        profileImage?: string;
        /** Number Format of the User */
        numberFormat?: string;
        /** Date Format of the User */
        dateFormat?: string;
        /** Settings of the Personal Space */
        settings?: object;
      }
  >;
}

export const seedDbConfig: SeedDbWithSpaces = {
  spaces: [
    {
      type: 'Organization',
      spaceName: 'M',
      description: 'M Space for Techdaten-Server ',
      contactPhoneNumber: ' ',
      contactEmail: ' ',
      spaceLogo: '/seed-files/mercedes-logo.png',
      owners: [1],
      settings: {
        'documentation.visible': false,
        'automation.visible': false,
        'configServer.visible': true, // actually not needed: by default every view is true
        'configServer.naming': 'Techdata Server',
      },
      members: [2],
      roles: [{}],
      roleMembers: {},
    },
    {
      type: 'Personal',
      tempId: 1,
      firstName: 'Admin',
      lastName: 'Strator',
      username: 'admin',
      initialPassword: '123456qwert',
      email: 'admin@ac.me',
      phoneNumber: '0123456789',
      profileImage: '/seed-files/user.png',
      numberFormat: '',
      dateFormat: '',
      settings: {
        'documentation.visible': false,
        'automation.visible': false,
        'configServer.visible': true, // actually not needed: by default every view is true
        'configServer.naming': 'Techdata Server',
      },
    },
    {
      type: 'Personal',
      tempId: 2,
      firstName: 'Max',
      lastName: 'Mustermann',
      username: 'max',
      initialPassword: '123456qwert',
      email: 'max@acme.de',
      phoneNumber: '0123456789',
      profileImage: '/seed-files/user2.png',
      numberFormat: '',
      dateFormat: '',
      settings: {},
    },
  ],
};

export default seedDbConfig;

```