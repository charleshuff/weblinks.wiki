# Edit this configuration file to define what should be installed on
# your system.  Help is available in the configuration.nix(5) man page
# and in the NixOS manual (accessible by running ‘nixos-help’).

{ config, pkgs, ... }:
# git test

{
  imports =
    [ # Include the results of the hardware scan.
      ./hardware-configuration.nix
    ];

  # Bootloader.
  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;
  boot.loader.efi.efiSysMountPoint = "/boot/efi";

  networking.hostName = "dell"; # Define your hostname.
  # networking.wireless.enable = true;  # Enables wireless support via wpa_supplicant.

  # Configure network proxy if necessary
  # networking.proxy.default = "http://user:password@proxy:port/";
  # networking.proxy.noProxy = "127.0.0.1,localhost,internal.domain";

  # Enable networking
  networking.networkmanager.enable = true;

  # Set your time zone.
  time.timeZone = "America/Los_Angeles";

  # Select internationalisation properties.
  i18n.defaultLocale = "en_US.UTF-8";

  i18n.extraLocaleSettings = {
    LC_ADDRESS = "en_US.UTF-8";
    LC_IDENTIFICATION = "en_US.UTF-8";
    LC_MEASUREMENT = "en_US.UTF-8";
    LC_MONETARY = "en_US.UTF-8";
    LC_NAME = "en_US.UTF-8";
    LC_NUMERIC = "en_US.UTF-8";
    LC_PAPER = "en_US.UTF-8";
    LC_TELEPHONE = "en_US.UTF-8";
    LC_TIME = "en_US.UTF-8";
  };


  # Flatpaks
  services.flatpak.enable = true;
  # Enable the X11 windowing system.
  services.xserver.enable = true;

  # Enable the GNOME Desktop Environment.
  services.xserver.displayManager.gdm.enable = true;
  services.xserver.desktopManager.gnome.enable = true;

  # Configure keymap in X11
  services.xserver = {
    layout = "us";
    xkbVariant = "";
  };

  # Enable CUPS to print documents.
  services.printing.enable = true;
  services.printing.drivers = [pkgs.brlaser];


  # enable syncthing
services = {
    syncthing = {
        enable = true;
        user = "charles";
        dataDir = "/home/charles/Documents";    # Default folder for new synced folders
        configDir = "/home/charles/Documents/.config/syncthing";   # Folder for Syncthing's settings and keys
    };
};
  ############################################################################################
  # services = {                                                                             #
  # syncthing = {                                                                            #
  #   enable = true;                                                                         #
  #   dataDir = "/home/charles/Dropbox";                                                     #
  #   configDir = "/home/charles/.config/syncthing";                                         #
  #   overrideDevices = true;     # overrides any devices added or deleted through the WebUI #
  #   overrideFolders = true;     # overrides any folders added or deleted through the WebUI #
  #   devices = {                                                                            #
  #     "device1" = { id = "DEVICE-ID-GOES-HERE"; };                                         #
  #     "device2" = { id = "DEVICE-ID-GOES-HERE"; };                                         #
  #   };                                                                                     #
  #   folders = {                                                                            #
  #     "Documents" = {        # Name of folder in Syncthing, also the folder ID             #
  #       path = "/home/charles/Documents";    # Which folder to add to Syncthing            #
  #       devices = [ "device1" "device2" ];      # Which devices to share the folder with   #
  #     };                                                                                   #
  #     };                                                                                   #
  # };};                                                                                     #
  ############################################################################################
  
  # Enable sound with pipewire.
  sound.enable = true;
  hardware.pulseaudio.enable = false;
  security.rtkit.enable = true;
  services.pipewire = {
    enable = true;
    alsa.enable = true;
    alsa.support32Bit = true;
    pulse.enable = true;
    # If you want to use JACK applications, uncomment this
    #jack.enable = true;

    # use the example session manager (no others are packaged yet so this is enabled by default,
    # no need to redefine it in your config for now)
    #media-session.enable = true;
  };
  services.udev.extraHwdb = ''
 evdev:name:AlpsPS/2 ALPS GlidePoint:dmi:*svnDellInc.:*pnLatitude7370**
  EVDEV_ABS_00=69:2899:28
  EVDEV_ABS_01=56:1405:27
  EVDEV_ABS_35=69:2899:28
  EVDEV_ABS_36=56:1405:27

'';
  # Enable touchpad support (enabled default in most desktopManager).
  # services.xserver.libinput.enable = true;

  # Define a user account. Don't forget to set a password with ‘passwd’.
  users.users.charles = {
    isNormalUser = true;
    description = "Charles Huff";
    extraGroups = [ "networkmanager" "wheel" "docker" "wireshark"];
    packages = with pkgs; [
    hunspell
    aspell
    dict

    hunspellDicts.en-us

    hunspellDicts.en-us-large
    ];
  };

  # Allow unfree packages
  nixpkgs.config.allowUnfree = true;
  programs.wireshark.enable = true;

  # List packages installed in system profile. To search, run:
  # $ nix search wget
  environment.systemPackages = with pkgs; [
  
  # add packages

    foliate
    python3
    pandoc
    multimarkdown
    nyxt
    flatpak-builder
    epiphany
    vim
    gns3-gui
    gns3-server
    gnucash
    kmymoney
    httpie
    libreoffice
    tcpdump
    calibre
    nodejs
    vscode
    powertop
    quickemu
    libinput
    firefox
    chromium
    pandoc
    qutebrowser
    mpv
    yt-dlp
    logseq
    pkgs.emacsPackages.markdown-mode
    wireshark
    vlc
    zotero
    evince
    picom
    wget
    pkgs.tailscale
    pkgs.gnome3.gnome-tweaks
    mu
    isync
    git
    bash
    emacs
    libtool
    libvterm
    gnumake
    cmake
    dash
    clang
    docker
  ];

  # Some programs need SUID wrappers, can be configured further or are
  # started in user sessions.
  # programs.mtr.enable = true;
  # programs.gnupg.agent = {
  #   enable = true;
  #   enableSSHSupport = true;
  # };

  # List services that you want to enable:

  # Enable the OpenSSH daemon.
  # services.openssh.enable = true;

  # Open ports in the firewall.
  # networking.firewall.allowedTCPPorts = [ ... ];
  # networking.firewall.allowedUDPPorts = [ ... ];
  # Or disable the firewall altogether.
  # networking.firewall.enable = false;

  # This value determines the NixOS release from which the default
  # settings for stateful data, like file locations and database versions
  # on your system were taken. It‘s perfectly fine and recommended to leave
  # this value at the release version of the first install of this system.
  # Before changing this value read the documentation for this option
  # (e.g. man configuration.nix or on https://nixos.org/nixos/options.html).
  system.stateVersion = "22.11"; # Did you read the comment?

  # tailscale enable
  networking.firewall.checkReversePath = "loose";
  services.tailscale.enable = true;

  # Dell trackpad 
  services.xserver.libinput.enable = true;

# Setting up flakes
  nix.settings.experimental-features = [ "nix-command" "flakes" ];

# fonts
  fonts.fonts = with pkgs; [ source-code-pro ];

# Docker stuff
  virtualisation.docker.enable = true;

}
