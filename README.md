# Common-Cyber-Threat.md
# Part A: Definitions 
## What is a cyber threat?
 Anything that has the potential to harm a computer system, network, or data
## What is a vulnerability?
A weakness or flaw in a computer system, software, network, or process that can be exploited by a cyber threat
## What is a cyber attack?
An Intentional attempt to gain unauthorized access to damage, disrupt, or steal information from a computer system or network
## Explain the difference between a threat, a vulnerability, and an attack.
 - A threat is a potential danger that could cause harm.
 - A vulnerability is a weakness that makes it possible for the threat to cause harm.
 - An attack is the actual action taken to exploit the vulnerability and cause damage.

# Part B: Research

  * Phishing
    
     A social-engineering attack where criminals impersonate a trusted entity (bank, company, colleague) to trick people into revealing sensitive information or clicking malicious links.
    * How it works:
      
      Attackers send emails, or messages that look legitimate, often creating urgency and directing victims to fake login pages that harvest credentials, or attaching malware-laden files.
    * Real-life example:
      
      The 2016 phishing attack on John Podesta (Hillary Clinton's campaign chairman) tricked him into entering his Gmail credentials on a fake Google security page, leading to a major email leak.
    * Protection:
      - Install and update reputable antivirus/anti-malware software
      - Keep operating systems and applications patched
      - Avoid downloading from untrusted sources
      - Use application whitelisting and restrict admin privileges
      - Regularly back up critical data
      
* Malware

  Malicious software designed to damage, disrupt, or gain unauthorized access to systems. Includes viruses, worms, trojans, spyware, and adware.
  
   * How it works:
    
     Malware infiltrates systems via infected downloads, email attachments, compromised websites, or removable media, then executes harmful actions—stealing           data, corrupting files, or granting remote access to attackers.
   * Real-life example:

     The Stuxnet worm (discovered 2010) targeted Iranian nuclear centrifuges, causing physical damage to industrial equipment—one of the first cyberweapons to         cause real-world destruction.
   * Protection:
      - Install and update reputable antivirus/anti-malware software
      - Keep operating systems and applications patched
      - Avoid downloading from untrusted sources
      - Use application whitelisting and restrict admin privileges
      - Regularly back up critical data
  
* Ransomware

   Malware that encrypts a victim's files or locks their system, with attackers demanding payment (usually cryptocurrency) for the decryption key.

    * How it works:
  
      Often delivered via phishing emails or exploited software vulnerabilities. Once executed, it encrypts files silently, then displays a ransom note with payment instructions and a deadline.
    * Real-life example:

      The 2017 WannaCry attack infected over 200,000 computers across 150 countries, exploiting a Windows vulnerability (EternalBlue) and crippling parts of the UK's National Health Service.
    * Protection:
      - Maintain offline, regularly tested backups
      - Patch systems promptly to close known vulnerabilities
      - Segment networks to limit spread
      - Use endpoint detection and response (EDR) tools
      - Train staff to avoid opening suspicious attachments
  
* Social Engineering

    The psychological manipulation of people into breaking security procedures or divulging confidential information, exploiting trust rather than technical flaws.

    * How it works:
    
       Attackers may impersonate IT staff, vendors, or executives (pretexting), tailgate into secure buildings, or use flattery, fear, or urgency to manipulate targets into granting access or information.

    * Real-life example:

       The 2020 Twitter Bitcoin scam, where attackers used social engineering (phone-based pretexting) to trick Twitter employees into granting access to internal admin tools, then hijacked high-profile accounts (Obama, Musk, Gates) to run a crypto scam.

    * Protection:

      - Establish clear verification protocols for sensitive requests
      - Conduct regular security-awareness training
      - Limit information shared publicly (e.g., on social media)
      - Implement strict access controls and the principle of least privilege
      - Encourage a culture where employees can question unusual requests without fear
        
* Password Attack
      
  Any attempt to obtain or guess a user's password to gain unauthorized system access, including brute-force, dictionary, credential stuffing, and keylogging attacks.

    * How it works:
      
        Attackers use automated tools to try many password combinations, use lists of commonly reused passwords from prior breaches (credential stuffing), or capture keystrokes via malware.

    * Real-life example:
    
        The 2012 LinkedIn breach exposed 117 million password hashes, many weakly encrypted; these were later cracked and reused in credential-stuffing attacks against other services for years afterward.

    * Protection:

      - Enforce strong, unique passwords and use password managers
      - Enable multi-factor authentication (MFA)
      - Implement account lockout after failed attempts
      - Avoid password reuse across services
      - Use rate-limiting/CAPTCHAs on login forms


# Part C: Critical Thinking

## Which cyber attack is most dangerous today, and why?

  Phishing is the most dangerous threat because it is the most common way attackers gain access and can lead to many other types of attacks. - The "danger" depends on whether you're measuring frequency/access versus severity of impact.

## Top three security measures for a bank IT manager
  * Multi-Factor Authentication (MFA) on all customer and employee accounts.
  
    Passwords alone are insufficient given credential-stuffing and phishing risks; MFA (SMS, authenticator app, or hardware token) drastically reduces the chance of unauthorized account access even if credentials are compromised.
  * Continuous monitoring and endpoint detection & response (EDR) with a Security Operations Center (SOC).
  
    Banks are high-value targets, so early detection of unusual behavior (unusual login locations, large transfers, malware signatures) is critical to stopping attacks before they cause major damage.
  * Employee and customer security-awareness training, combined with strict access controls (least privilege).
  
    Since social engineering and phishing are the most common entry points, ensuring staff can recognize and report suspicious activity — paired with limiting who can access sensitive systems — closes off the human vulnerability that technical controls alone can't fully address.
