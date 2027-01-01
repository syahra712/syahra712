<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/syahra712/syahra712/main/assets/hero-light.svg"/>
  <img src="https://raw.githubusercontent.com/syahra712/syahra712/main/assets/hero.svg" alt="Syed Ahnaf Raza — AI Engineer and open-source contributor" width="100%"/>
</picture>

<a href="https://syedahnafrazaportfolio-syed-ahnaf-razas-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/syed-ahnaf-raza"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/pulls?q=is%3Apr+author%3Asyahra712+-user%3Asyahra712+-user%3Aahnaf-lab"><img src="https://img.shields.io/badge/Upstream_PRs-see_all-3fb950?style=for-the-badge&logo=github&logoColor=white" alt="All upstream pull requests"/></a>

</div>

I build **RAG systems, LLM agents and data pipelines**, and I fix bugs in the open-source projects they're built on. When something breaks in a library I depend on, I read the source, reproduce the bug and send the fix upstream.

**Right now**
- 🔧 Contributing across the **LLM-agent stack**, with PRs open in litellm, crewAI, dspy, smolagents, mem0 and markitdown
- 🔤 Building [**urdukit**](https://github.com/syahra712/urdukit), NLP tooling for Urdu, a language that 230M people speak and few libraries support
- 💼 PMO @ [VentureDive](https://pk.linkedin.com/company/venturedive) · Software Engineering @ Bahria University

---

## 🔧 Merged upstream

<!-- latest starts -->
**Latest merge:** [Parsing - Keep color range in guessit parser quality](https://github.com/Flexget/Flexget/pull/5258) in **Flexget/Flexget** · 2027-01-01
<!-- latest ends -->

<!-- merged starts -->
| Project | ⭐ | Area | What I fixed |
|---|:--:|---|---|
| [**docling-project/docling**](https://github.com/docling-project/docling) | `73k` | document AI · VLMs | [Coerce MLX bfloat16 logprobs to float in VlmPredictionToken](https://github.com/docling-project/docling/pull/4005) |
| [**BerriAI/litellm**](https://github.com/BerriAI/litellm) | `67k` | LLM gateway · billing | [Don't retire a completed batch from cost recovery while output_file_id is lagging](https://github.com/BerriAI/litellm/pull/37715) |
| [**nltk/nltk**](https://github.com/nltk/nltk) | `15k` | machine learning | [Fix bare raise outside except block in sem.util.root_semrep](https://github.com/nltk/nltk/pull/3997)<br/>[Fix NameError in UndirectedTypeRaise.can_combine](https://github.com/nltk/nltk/pull/3999)<br/>[Replace Python 2 protocol methods and stale names that Python 3 never reaches](https://github.com/nltk/nltk/pull/4021) |
| [**sshuttle/sshuttle**](https://github.com/sshuttle/sshuttle) | `14k` | networking · firewalls | [pf exclusions ignored under a wider include since rules became quick](https://github.com/sshuttle/sshuttle/pull/1270)<br/>[Skip hostwatch when the server has no os.fork](https://github.com/sshuttle/sshuttle/pull/1271)<br/>[Keep the tunnel up when a DNS or UDP reply cannot be sent](https://github.com/sshuttle/sshuttle/pull/1273)<br/>[Drop the zone id of a link-local nameserver from nft rules](https://github.com/sshuttle/sshuttle/pull/1272)<br/>[Reject an out-of-range --listen port with a clear error](https://github.com/sshuttle/sshuttle/pull/1312)<br/>[Report an invalid --listen value as a usage error](https://github.com/sshuttle/sshuttle/pull/1313)<br/>[Reject --tmark values that are not plain hex](https://github.com/sshuttle/sshuttle/pull/1314)<br/>[Match an IPv6 nameserver with /128, not /32](https://github.com/sshuttle/sshuttle/pull/1323)<br/>[Accept one-character namespace names and segments](https://github.com/sshuttle/sshuttle/pull/1322)<br/>[Report an invalid --remote port as a fatal error](https://github.com/sshuttle/sshuttle/pull/1320)<br/>[Ignore blank lines and indented comments in config files](https://github.com/sshuttle/sshuttle/pull/1319)<br/>[Set up a family that has nameservers but no subnets](https://github.com/sshuttle/sshuttle/pull/1321)<br/>[Don't add IPv6 auto nets when there is no IPv6 listener](https://github.com/sshuttle/sshuttle/pull/1325)<br/>[Ignore non-ASCII bytes in netstat output in hostwatch](https://github.com/sshuttle/sshuttle/pull/1338)<br/>[Ignore non-ASCII host names in hostwatch](https://github.com/sshuttle/sshuttle/pull/1339)<br/>[Keep hostname case when a port is given with -r](https://github.com/sshuttle/sshuttle/pull/1348) |
| [**biopython/biopython**](https://github.com/biopython/biopython) | `5.3k` | bioinformatics | [Fix unformatted placeholder in double complement error message](https://github.com/biopython/biopython/pull/5393) |
| [**tox-dev/tox**](https://github.com/tox-dev/tox) | `4k` | Python test tooling | [Keep the packaging backend captured with --no-capture](https://github.com/tox-dev/tox/pull/4164)<br/>[Keep --no-index when an index URL follows it](https://github.com/tox-dev/tox/pull/4187)<br/>[Round durations before splitting into units](https://github.com/tox-dev/tox/pull/4420)<br/>[Read pypy-3.10 as one factor next to other factors](https://github.com/tox-dev/tox/pull/4404) |
| [**kubeflow/spark-operator**](https://github.com/kubeflow/spark-operator) | `3.2k` | apache spark | [Convert Spark memory units in PodGroup min resources](https://github.com/kubeflow/spark-operator/pull/3250) |
| [**pyro-ppl/numpyro**](https://github.com/pyro-ppl/numpyro) | `2.8k` | bayesian inference | [Parse JAX_ENABLE_X64 as a boolean string in enable_x64](https://github.com/pyro-ppl/numpyro/pull/2394) |
| [**aboutcode-org/scancode-toolkit**](https://github.com/aboutcode-org/scancode-toolkit) | `2.7k` | license compliance | [Cap pluggy below 1.7.0](https://github.com/aboutcode-org/scancode-toolkit/pull/5364) |
| [**Pyomo/pyomo**](https://github.com/Pyomo/pyomo) | `2.6k` | linear programming | [Fix UnboundLocalError in quadratic walker for InvalidNumber * zero-constant products](https://github.com/Pyomo/pyomo/pull/4063) |
| [**scikit-learn-contrib/category_encoders**](https://github.com/scikit-learn-contrib/category_encoders) | `2.5k` |  | [Keep JamesStein binary-model mu local instead of module-global](https://github.com/scikit-learn-contrib/category_encoders/pull/547) |
| [**neuropsychology/NeuroKit**](https://github.com/neuropsychology/NeuroKit) | `2.5k` | biosignals | [Hrv_rsa(): compute RSA_PorgesBohrer on heart period, not heart rate](https://github.com/neuropsychology/NeuroKit/pull/1231)<br/>[Signal_formatpeaks(): drop every nan index together with its value](https://github.com/neuropsychology/NeuroKit/pull/1237)<br/>[Signal_flatline(): count a constant signal as flat](https://github.com/neuropsychology/NeuroKit/pull/1251)<br/>[Mad(): center each slice on its own median when an axis is given](https://github.com/neuropsychology/NeuroKit/pull/1263)<br/>[Eog_intervalrelated(): raise for a DataFrame without EOG_Rate](https://github.com/neuropsychology/NeuroKit/pull/1254)<br/>[Emg_intervalrelated(): check that the amplitude columns exist](https://github.com/neuropsychology/NeuroKit/pull/1253)<br/>[Signal_filter(): warn instead of raising TypeError when only lowcut exceeds Nyquist](https://github.com/neuropsychology/NeuroKit/pull/1279) |
| [**simonw/sqlite-utils**](https://github.com/simonw/sqlite-utils) | `2.3k` | cli | [Enable_fts(): accept a one-shot iterator for columns](https://github.com/simonw/sqlite-utils/pull/903) |
| [**Flexget/Flexget**](https://github.com/Flexget/Flexget) | `2k` | automation | [Parsing - Keep color range in guessit parser quality](https://github.com/Flexget/Flexget/pull/5258) |
| [**ceph/ceph-ansible**](https://github.com/ceph/ceph-ansible) | `1.8k` | ansible | [Ceph_pool: fix arguments passed to list_pools()](https://github.com/ceph/ceph-ansible/pull/7744) |
| [**pybamm-team/PyBaMM**](https://github.com/pybamm-team/PyBaMM) | `1.8k` | batteries | [Fix kinetics `__all__` listing inverse kinetics submodules](https://github.com/pybamm-team/PyBaMM/pull/5970)<br/>[Keep FuzzyDict.search labels aligned when the term list has blank entries](https://github.com/pybamm-team/PyBaMM/pull/6019)<br/>[Keep the voltage of a "Charge at X V" step string positive](https://github.com/pybamm-team/PyBaMM/pull/6041) |
| [**jupyterlab/jupyterlab-git**](https://github.com/jupyterlab/jupyterlab-git) | `1.6k` | git | [Fix inverted versioning flag in the clone dialog](https://github.com/jupyterlab/jupyterlab-git/pull/1553) |
| [**fossasia/voxbento**](https://github.com/fossasia/voxbento) | `1.6k` | web API · access control | [Scope admin transcript routes to the requested event](https://github.com/fossasia/voxbento/pull/813) |
| [**fossasia/veditor**](https://github.com/fossasia/veditor) | `1.5k` |  | [Show app INFO logs so the dev verification link is visible](https://github.com/fossasia/veditor/pull/317) |
| [**mpmath/mpmath**](https://github.com/mpmath/mpmath) | `1.3k` | arbitrary precision | [Flip rounding direction when negating in mpf_gamma(type=3) (fixes iv.loggamma)](https://github.com/mpmath/mpmath/pull/1204)<br/>[Respect directed rounding in mpf_atan2() (fixes iv.atan2 enclosures)](https://github.com/mpmath/mpmath/pull/1203)<br/>[Call lower_gamma() directly in the _gamma3() fallback (fixes #467)](https://github.com/mpmath/mpmath/pull/1210)<br/>[Evaluate fp.bessely() at integer order in mp context (fixes #497)](https://github.com/mpmath/mpmath/pull/1212)<br/>[Handle infinite complex arguments in root() and cbrt()](https://github.com/mpmath/mpmath/pull/1227)<br/>[Return 0 from fp.rgamma() at the poles of gamma()](https://github.com/mpmath/mpmath/pull/1228)<br/>[Evaluate the real part of complex expm1() accurately](https://github.com/mpmath/mpmath/pull/1222)<br/>[Handle non-finite complex arguments in digamma()](https://github.com/mpmath/mpmath/pull/1224)<br/>[Fix loss of accuracy in harmonic() for tiny real arguments](https://github.com/mpmath/mpmath/pull/1236)<br/>[Fix zeta() precision loss when (a+k)^-s terms cancel](https://github.com/mpmath/mpmath/pull/1249)<br/>[Fix loss of accuracy in polylog(1, z) for small z](https://github.com/mpmath/mpmath/pull/1248)<br/>[Fix loss of accuracy in harmonic() for small complex arguments](https://github.com/mpmath/mpmath/pull/1247) |
| [**pytroll/satpy**](https://github.com/pytroll/satpy) | `1.2k` | closember | [Fix debug log message for repeated record classes in eps_l1b reader](https://github.com/pytroll/satpy/pull/3506) |
| [**apache/iceberg-python**](https://github.com/apache/iceberg-python) | `1.2k` | apache | [Preserve null maps when projecting a map of structs](https://github.com/apache/iceberg-python/pull/4118) |
| [**guessit-io/guessit**](https://github.com/guessit-io/guessit) | `965` | filename | [Detect HDR10+](https://github.com/guessit-io/guessit/pull/972)<br/>[Keep every dot of an abbreviation that starts the title](https://github.com/guessit-io/guessit/pull/995) |
| [**ArduPilot/pymavlink**](https://github.com/ArduPilot/pymavlink) | `760` |  | [Mavwp: keep legacy rally file altitude in metres](https://github.com/ArduPilot/pymavlink/pull/1316)<br/>[Mavgen: create the output folder for single-file generators](https://github.com/ArduPilot/pymavlink/pull/1359) |
| [**SciTools/iris**](https://github.com/SciTools/iris) | `730` | data analysis | [Show the offending object in CubeList non-cube error](https://github.com/SciTools/iris/pull/7348)<br/>[Return the datum's inverse flattening from GeogCS](https://github.com/SciTools/iris/pull/7355) |
| [**datalad/datalad**](https://github.com/datalad/datalad) | `688` | closember | [Close the reader pipe at EOF so an abandoned result generator does not leak FDs](https://github.com/datalad/datalad/pull/7971)<br/>[LineSplitter: do not split a CRLF that arrives in two chunks](https://github.com/datalad/datalad/pull/7989)<br/>[Ensure_list_from_str: drop empty items, so a multi-line url_re no longer matches every URL](https://github.com/datalad/datalad/pull/7995)<br/>[Json_py.load: honor compressed when re-reading for fixups](https://github.com/datalad/datalad/pull/8000)<br/>[EnsureBool: accept bytes labels as documented](https://github.com/datalad/datalad/pull/7998)<br/>[Json_py.dump: accept a file name without a directory part](https://github.com/datalad/datalad/pull/8010) |
| [**pymc-devs/pytensor**](https://github.com/pymc-devs/pytensor) | `659` | ai | [Index 0-d MakeVector inputs instead of calling .item() in numba](https://github.com/pymc-devs/pytensor/pull/2503)<br/>[Propagate NaN in median like numpy](https://github.com/pymc-devs/pytensor/pull/2695) |
| [**mozilla/ai-dev**](https://github.com/mozilla/ai-dev) | `588` | agentic ai | [Keep full comment text when rendering Phabricator revisions](https://github.com/mozilla/ai-dev/pull/7197) |
| [**GoogleCloudPlatform/professional-services-data-validator**](https://github.com/GoogleCloudPlatform/professional-services-data-validator) | `540` |  | [Convert Impala connection options given as strings to their real types](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1852)<br/>[Use UTF-8 for stdout so non-ASCII results can be printed on Windows](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1853)<br/>[Do not split --filters on PostgreSQL style :: type casts](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1861)<br/>[Ignore a target primary key with columns missing from the source](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1870)<br/>[Keep the requested log level when a deprecated option is used](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1868)<br/>[Fail configs list when no validation YAML files are found](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1869)<br/>[Keep NULL binary UUIDs as NULL when casting them to strings](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1872)<br/>[Trim spaces around items in comma separated column arguments](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1883)<br/>[List the files in a GCS directory given without a trailing slash](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1874)<br/>[Only replace the leading zero in Oracle and Db2 strftime %e](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1871)<br/>[Raise a clear error when partitioning a table with fewer than two rows](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1893)<br/>[Test: Run BigQuery unit tests without a default GCP project](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1922)<br/>[Support ibm-db-sa 0.5.0 type reflection in the Db2 backend](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pull/1930) |
| [**holoviz/param**](https://github.com/holoviz/param) | `527` | attributes | [Use a class-level default set after the parameters were looked up](https://github.com/holoviz/param/pull/1219) |
| [**internetarchive/openlibrary-client**](https://github.com/internetarchive/openlibrary-client) | `514` |  | [URL-encode Author.search and Work.search query parameters](https://github.com/internetarchive/openlibrary-client/pull/454) |
| [**readthedocs/sphinx-autoapi**](https://github.com/readthedocs/sphinx-autoapi) | `497` |  | [Fix recursion when a nested class inherits from its enclosing class](https://github.com/readthedocs/sphinx-autoapi/pull/572)<br/>[Fix method signatures when self is positional-only or absent](https://github.com/readthedocs/sphinx-autoapi/pull/577) |
| [**fsspec/universal_pathlib**](https://github.com/fsspec/universal_pathlib) | `418` | fsspec | [Match relative patterns from the right in UPath.match](https://github.com/fsspec/universal_pathlib/pull/568) |
| [**fortran-lang/fortls**](https://github.com/fortran-lang/fortls) | `352` | fortls | [Handle mixed quotes in find_paren_match](https://github.com/fortran-lang/fortls/pull/569) |
| [**wradlib/wradlib**](https://github.com/wradlib/wradlib) | `323` | hacktoberfest | [Show filename in read_gamic_hdf5 error for non-GAMIC files](https://github.com/wradlib/wradlib/pull/803)<br/>[Prob_round returns 0 for 0 and no longer modifies its input](https://github.com/wradlib/wradlib/pull/811) |
| [**gammapy/gammapy**](https://github.com/gammapy/gammapy) | `297` | astronomy | [Fix missing f-prefix in two error messages](https://github.com/gammapy/gammapy/pull/6918)<br/>[Fix to_dict() for big-endian arrays in four models](https://github.com/gammapy/gammapy/pull/6952) |
| [**openSUSE/opi**](https://github.com/openSUSE/opi) | `295` | cli | [Fetch file:// and $releasever gpgkeys correctly when asking to keep a key](https://github.com/openSUSE/opi/pull/227) |
| [**apache/solr-operator**](https://github.com/apache/solr-operator) | `286` | aks | [Let a SolrCloud be deleted when its providedConfigMap is gone](https://github.com/apache/solr-operator/pull/888) |
| [**scikit-hep/uproot**](https://github.com/scikit-hep/uproot) | `277` | analysis | [Handle negative and out-of-range indexes in TAxis.__getitem__](https://github.com/scikit-hep/uproot/pull/1765)<br/>[Write RNTuple data whose lists are all empty](https://github.com/scikit-hep/uproot/pull/1812)<br/>[Accept list and tuple bin edges in RooCurve.to_boost](https://github.com/scikit-hep/uproot/pull/1839) |
| [**StingraySoftware/stingray**](https://github.com/StingraySoftware/stingray) | `232` | astronomy | [Fix gti __all__ entry and accept list GTIs in get_btis](https://github.com/StingraySoftware/stingray/pull/991)<br/>[Fix vertical hue lines and ref_angle in power-color state labels](https://github.com/StingraySoftware/stingray/pull/999)<br/>[Keep fractional counts when rebinning integer data](https://github.com/StingraySoftware/stingray/pull/1007)<br/>[Fix integrate_power_in_frequency_range for a range inside one bin](https://github.com/StingraySoftware/stingray/pull/1012)<br/>[Fix nearest_power_of_two returning the wrong power of two](https://github.com/StingraySoftware/stingray/pull/1030)<br/>[Accept dt as the bin width in create_gti_from_condition](https://github.com/StingraySoftware/stingray/pull/1032)<br/>[Fix p_to_f truncating frequencies for integer periods](https://github.com/StingraySoftware/stingray/pull/1033)<br/>[Fix split_gtis_by_exposure when no gap exceeds new_interval_if_gti_sep](https://github.com/StingraySoftware/stingray/pull/1034)<br/>[Fix shift_and_add reading past the spectrum when nbins is wider than it](https://github.com/StingraySoftware/stingray/pull/1031)<br/>[Use the 1/(N-1) sample variance in excess_variance and Covariancespectrum](https://github.com/StingraySoftware/stingray/pull/1063) |
| [**neurostuff/NiMARE**](https://github.com/neurostuff/NiMARE) | `223` | meta analysis | [Keep the right-hand image basepath in Studyset.merge](https://github.com/neurostuff/NiMARE/pull/1182) |
| [**python-quantities/python-quantities**](https://github.com/python-quantities/python-quantities) | `220` |  | [Keep units in np.ptp with NumPy 2](https://github.com/python-quantities/python-quantities/pull/281)<br/>[Honour axis and out in Quantity.nanmax, nanmin, nanargmax and nanargmin](https://github.com/python-quantities/python-quantities/pull/294) |
| [**getmail6/getmail6**](https://github.com/getmail6/getmail6) | `178` |  | [#277: malformed POP3 UIDL/LIST aborts only the affected account](https://github.com/getmail6/getmail6/pull/284)<br/>[#281: clear IMAP mailbox state when EXPUNGE fails in close_mailbox](https://github.com/getmail6/getmail6/pull/290)<br/>[Multidrop IMAP: keep an encoded envelope header as one text value](https://github.com/getmail6/getmail6/pull/292)<br/>[Report malformed tuple settings as configuration errors](https://github.com/getmail6/getmail6/pull/293)<br/>[Use an absolute uid_cache file name instead of ignoring it](https://github.com/getmail6/getmail6/pull/294)<br/>[Parse IMAP LIST responses with a NIL delimiter or mixed-case flags](https://github.com/getmail6/getmail6/pull/295)<br/>[Don't crash when a filter or MDA writes non-UTF-8 text to stderr](https://github.com/getmail6/getmail6/pull/296)<br/>[Reject ssl_fingerprints that are not hex](https://github.com/getmail6/getmail6/pull/297)<br/>[Getmail_fetch: fix the -m/--message option](https://github.com/getmail6/getmail6/pull/301)<br/>[#177: fall back to rename when Maildir delivery cannot hard link](https://github.com/getmail6/getmail6/pull/302) |
| [**theochem/iodata**](https://github.com/theochem/iodata) | `177` | computational biology | [Keep MOL2 atomic charges when a status bit follows them](https://github.com/theochem/iodata/pull/410)<br/>[Compare MWFN electron counts with a tolerance](https://github.com/theochem/iodata/pull/432) |
| [**scikit-hep/particle**](https://github.com/scikit-hep/particle) | `169` | analysis | [R-parity of squarks and sleptons](https://github.com/scikit-hep/particle/pull/811)<br/>[Format negative values in str_with_unc](https://github.com/scikit-hep/particle/pull/827) |
| [**QubesOS/qubes-core-admin**](https://github.com/QubesOS/qubes-core-admin) | `152` |  | [Utils: fix error message for duplicate entry points](https://github.com/QubesOS/qubes-core-admin/pull/916) |
| [**scikit-hep/hist**](https://github.com/scikit-hep/hist) | `141` | histogram | [Raise for missing exact names in wildcard category lists](https://github.com/scikit-hep/hist/pull/738)<br/>[Accept NumPy integer arrays in from_columns](https://github.com/scikit-hep/hist/pull/748)<br/>[Support dividing a Stack by a scalar or array](https://github.com/scikit-hep/hist/pull/761)<br/>[Accept plain lists and scalars in fill_flattened](https://github.com/scikit-hep/hist/pull/759) |
| [**openfoodfacts/open-prices**](https://github.com/openfoodfacts/open-prices) | `118` | crowdsourcing | [API: accept `location_id` when updating a proof](https://github.com/openfoodfacts/open-prices/pull/1476) |
| [**theochem/grid**](https://github.com/theochem/grid) | `105` | clenshaw curtis | [Return an empty LocalGrid when no point is within the radius](https://github.com/theochem/grid/pull/344)<br/>[Accept NumPy integers when indexing Grid, OneDGrid and PeriodicGrid](https://github.com/theochem/grid/pull/346) |
| [**ga4gh/vrs-python**](https://github.com/ga4gh/vrs-python) | `69` | bioinformatics | [Reject trailing input in beacon, gnomAD and SPDI translators](https://github.com/ga4gh/vrs-python/pull/670)<br/>[Handle indefinite Range bound of 0 in normalize](https://github.com/ga4gh/vrs-python/pull/688)<br/>[Keep existing references in list attributes in ga4gh_enref](https://github.com/ga4gh/vrs-python/pull/699) |
| [**pypa/distlib**](https://github.com/pypa/distlib) | `69` | Python packaging | [Use the Python-2.0.1 SPDX license identifier](https://github.com/pypa/distlib/pull/276)<br/>[Keep multi-digit Python versions in split_filename()](https://github.com/pypa/distlib/pull/293) |
| [**sugarlabs/www-v2**](https://github.com/sugarlabs/www-v2) | `67` | hacktoberfest | [Redirect /music-blocks to /musicblocks](https://github.com/sugarlabs/www-v2/pull/1082) |
| [**scipy/xsf**](https://github.com/scipy/xsf) | `47` |  | [Smirnovp: avoid int overflow in derivative coefficient for large n](https://github.com/scipy/xsf/pull/320) |
| [**pyccel/sympde**](https://github.com/pyccel/sympde) | `25` | finite elements | [Keep the physical dimension of mappings in Domain.export / Domain.from_file](https://github.com/pyccel/sympde/pull/201)<br/>[Treat the 2D curl of a scalar function as the vector curl](https://github.com/pyccel/sympde/pull/206)<br/>[Raise a clear error for dot/cross of scalar-valued functions](https://github.com/pyccel/sympde/pull/210) |
| [**arviz-devs/arviz-stats**](https://github.com/arviz-devs/arviz-stats) | `21` |  | [Stabilize stacking weights against overflow in exp of pointwise ELPD](https://github.com/arviz-devs/arviz-stats/pull/501)<br/>[Fit the left Pareto tail correctly for unsigned integer draws](https://github.com/arviz-devs/arviz-stats/pull/538)<br/>[Accept NumPy scalar bandwidths in KDE](https://github.com/arviz-devs/arviz-stats/pull/558)<br/>[Count unique values per draw over all observation dims in point_interval_unique](https://github.com/arviz-devs/arviz-stats/pull/551)<br/>[Accept NumPy scalars as bayes_factor reference values](https://github.com/arviz-devs/arviz-stats/pull/557) |
| [**SciTools/ncdata**](https://github.com/SciTools/ncdata) | `16` |  | [Replace deprecated licence config in pyproject.toml](https://github.com/SciTools/ncdata/pull/268) |
| [**konflux-ci/rpm-lockfile-prototype**](https://github.com/konflux-ci/rpm-lockfile-prototype) | `16` |  | [Handle registry port numbers in image specs](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/184)<br/>[Add --tls-verify option for skopeo calls](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/186)<br/>[Remove the temporary rpmdb cache directory when it is not used](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/189)<br/>[Honour false/no spellings of 'enabled' in .repo files](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/188)<br/>[Pass --tls-verify to skopeo when loading variables from images](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/187)<br/>[Treat images without labels as having no variables](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/191)<br/>[Do not retry with filelists when they were already downloaded](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/192)<br/>[Treat only http(s):// locations as URLs in repo files](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/193)<br/>[Raise a clear error when no compose matches the filters](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/194)<br/>[Escape double quotes in assumed-provides repodata](https://github.com/konflux-ci/rpm-lockfile-prototype/pull/197) |
| [**fossology/fossology-python**](https://github.com/fossology/fossology-python) | `15` | automation | [Don't send "None" as the folder description](https://github.com/fossology/fossology-python/pull/212) |
| [**spacetelescope/vo-models**](https://github.com/spacetelescope/vo-models) | `7` |  | [Convert UTC offsets in UTCTimestamp instead of discarding them](https://github.com/spacetelescope/vo-models/pull/45) |
| [**plone/plone.event**](https://github.com/plone/plone.event) | `5` |  | [Pass re.MULTILINE to re.sub as flags, not as count](https://github.com/plone/plone.event/pull/71) |
| [**apache/solr-orbit**](https://github.com/apache/solr-orbit) | `4` | apache | [Build the Docker image on Python 3.13, inside requires-python](https://github.com/apache/solr-orbit/pull/126)<br/>[Page through collections with SolrClient.search in create-workload](https://github.com/apache/solr-orbit/pull/125)<br/>[Restore metrics.metrics_store_class so solr-orbit stop works again](https://github.com/apache/solr-orbit/pull/124)<br/>[Create ClusterEnvironmentInfo so --telemetry cluster-environment-info works](https://github.com/apache/solr-orbit/pull/135)<br/>[Add a make licenses target that generates THIRD_PARTY.md](https://github.com/apache/solr-orbit/pull/133)<br/>[Count failed bulk-index batches once in the reported weight](https://github.com/apache/solr-orbit/pull/151)<br/>[Report raw-request HTTP errors as failed requests](https://github.com/apache/solr-orbit/pull/152)<br/>[Show a three-node cluster example in the quickstart](https://github.com/apache/solr-orbit/pull/132) |
| [**apache/solr-orbit-workloads**](https://github.com/apache/solr-orbit-workloads) | `2` | apache | [Nyc_taxis: draw randomized dates from each operation's facet window](https://github.com/apache/solr-orbit-workloads/pull/23)<br/>[Geonames: keep place names that contain a comma whole in terms queries](https://github.com/apache/solr-orbit-workloads/pull/25) |
<!-- merged ends -->

<!-- review starts -->
<details>
<summary><b>🕐 In review: 87 PRs across 62 projects</b>, including markitdown, mem0, litellm, crewAI, agno, dspy, ardupilot…</summary>

<br/>

| Project | ⭐ | Fix |
|---|:--:|---|
| [microsoft/markitdown](https://github.com/microsoft/markitdown/pull/2302) | `206k` | Refactor ImageConverter to reuse llm_caption helper |
| [mem0ai/mem0](https://github.com/mem0ai/mem0/pull/7001) | `71k` | Dispatch add_embeddings on actual signature |
| [BerriAI/litellm](https://github.com/BerriAI/litellm/pull/45952) | `67k` | Route GPT-5.4+ function-tool calls through the Responses API |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI/pull/8040) | `62k` | Opt-in deferred tool loading via Responses tool search |
| [agno-agi/agno](https://github.com/agno-agi/agno/pull/9596) | `44k` | Chain exception causes in tool, model, and vectordb error paths |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy/pull/10227) | `40k` | Add sort_keys=True to tool call/result JSON serialization |
| [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot/pull/34806) | `17k` | Tools: param_unpack.py: support param.pck files with defaults |
| [arrow-py/arrow](https://github.com/arrow-py/arrow/pull/1391) | `9.1k` | Use calendar months for humanize month and quarter granularity |
| [marshmallow-code/marshmallow](https://github.com/marshmallow-code/marshmallow/pull/3073) | `7.2k` | Reject leading/trailing hyphen in the last domain label in validate.Email |
| [containers/podman-compose](https://github.com/containers/podman-compose/pull/1581) | `6.3k` | Support passing --scale multiple times |
| [skorch-dev/skorch](https://github.com/skorch-dev/skorch/pull/1175) | `6.2k` | Restore best score in PassthroughScoring when continuing training |
| [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast/pull/1328) | `5.1k` | Include original error in prophet adapter import message |

<sub>[See every open PR →](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20author%3Asyahra712%20-user%3Aahnaf-lab%20-user%3Asyahra712)</sub>

</details>
<!-- review ends -->

<sub>This section updates itself every 6 hours from the GitHub API. See [`scripts/update.py`](scripts/update.py).</sub>

---

## 🚀 Things I've built

<table>
<tr>
<td width="50%" valign="top">

### [🔤 urdukit](https://github.com/syahra712/urdukit)
A zero-dependency **Urdu NLP toolkit** for normalization, tokenization, stopwords, stemming and Roman-Urdu transliteration. `pip install` and go: no TensorFlow and no model downloads.

`Python` `NLP` `low-resource languages`

</td>
<td width="50%" valign="top">

### [🛠️ HizmatAI](https://github.com/syahra712/aihack-hizmatai)
A two-sided **agentic booking platform** for Pakistan's informal economy. A 6-agent Google ADK pipeline on Gemini connects customers with home-service providers in Urdu, Roman-Urdu and English.

`multi-agent` `Flutter` `FastAPI` `React`

</td>
</tr>
<tr>
<td valign="top">

### [🕸️ Graph-Augmented Research Agent](https://github.com/syahra712/Graph-Augmented-Intelligent-Research-Agent)
A research agent that goes beyond plain RAG: it combines embedding similarity with **co-citation and bibliographic coupling** for literature search, gap analysis, plagiarism detection and citation formatting.

`RAG` `citation graphs` `LLM agents`

</td>
<td valign="top">

### [🌫️ AQI forecasting pipeline](https://github.com/syahra712/AQI10Pearls)
An end-to-end **MLOps** pipeline. Scheduled ingestion feeds a Hopsworks feature store, models retrain automatically, and a live dashboard shows the forecasts, all running on GitHub Actions.

`MLOps` `feature store` `time series`

</td>
</tr>
<tr>
<td valign="top">

### [🫥 hiddenink](https://github.com/syahra712/hiddenink)
*Find the ink you can't see.* It detects and cleans invisible Unicode, homoglyphs and container metadata, and decides for each occurrence whether the character is a hidden mark or real content.

`Python` `text security` `zero-dep`

</td>
<td valign="top">

### [🌳 yaadain](https://github.com/syahra712/yaadain)
A living **family tree for Urdu-speaking elders with memory loss**. It's an offline-first Flutter app built for reminiscence and simulated-presence therapy.

`Flutter` `Dart` `health`

</td>
</tr>
</table>

<sub>More: [BridgeSign](https://github.com/syahra712/AIProject-BridgeSign) (real-time ASL recognition) · [EcoViz](https://github.com/syahra712/DataVisualzationEcoViz) (emissions dashboards and model benchmark) · [TumorVision](https://github.com/syahra712/PEC-Hackathon) (MRI classification with Grad-CAM) · [AES-RSA](https://github.com/syahra712/AES-RSA) (hybrid encryption service)</sub>

---

## 🎖️ Experience & credentials

| | |
|---|---|
| 💼 **Experience** | PMO @ **VentureDive** · Technical APM @ **CodeAvenue** · RAG / LLM systems @ **Sybrid** · ML pipelines @ **10Pearls** |
| 🏆 **Awards** | Regional Winner, **National Agentic AI Hackathon** |
| 📜 **Certs** | Oracle **Generative AI Professional** · Stanford **ML Specialization** · Microsoft **PL-300** · Google **Project Management** |
| 🌱 **Leadership** | Hult Prize Campus Director · VP, Bahria University Development Society |

## 🛠️ Stack

| | |
|---|---|
| **AI / ML** | PyTorch · TensorFlow · Hugging Face · LangChain · Google ADK · spaCy · RAG · LLM agents |
| **Languages** | Python · TypeScript · JavaScript · Dart · SQL |
| **Build & ship** | FastAPI · React · Next.js · Flutter · Docker · MongoDB · GitHub Actions · n8n |

---

<div align="center">
<sub>Open to <b>AI/ML engineering</b> and <b>applied AI project management</b> roles · If you maintain a Python project and have a gnarly bug, I'd like to hear about it.</sub>
</div>
